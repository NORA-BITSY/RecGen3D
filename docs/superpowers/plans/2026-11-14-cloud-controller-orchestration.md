# Cloud Controller Orchestration & Workload Reallocation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Establish `workstation-controller` (always-on `e2-micro`) as the 24/7 bastion, workload orchestrator, and wake/sleep coordinator, while transitioning `ubuntu-dev-vm` (`e2-standard-4`) to a secure on-demand node that auto-sleeps when idle and has zero public internet exposure.

**Architecture:** 
1. `workstation-controller` acts as an always-on jump host (bastion) reachable over Tailscale and IAP, running lightweight background watchers (`pierce-dbx-watch`) and scheduling batch jobs.
2. `ubuntu-dev-vm` is detached from public IPv4, running inside private VPC (`10.128.0.2`), with an idle watchdog that powers down the VM after 45 minutes of inactivity.
3. Daily batch workloads (`housing-market`, `mn-property-market`) are triggered by the controller (wake -> execute -> sleep), preventing the large VM from running 24/7.
4. Client SSH (`~/.ssh/config`) routes through `workstation-controller` via `ProxyJump`, automatically reaching the workstation over high-speed internal VPC (0.5ms).

**Tech Stack:** Google Cloud Engine REST API, systemd timers & services, OpenSSH ProxyJump, Python 3, Tailscale, bash.

**Spec:** User directive for cloud cost control, central controller bastion architecture, and workstation workload reallocation.

## Global Constraints
- Do not disrupt running containers, local databases, or active project data on `ubuntu-dev-vm`.
- Private key files must remain strictly protected; never log or print private credentials.
- Workstation must remain easily accessible on-demand from Pat's thin client Mac.
- Outbound connectivity on `ubuntu-dev-vm` must be preserved through GCP Cloud NAT.

## Review Focus
1. **Network Connectivity Failure**: Removing public IP from `ubuntu-dev-vm` must not break outbound internet access (e.g. `curl`, `pip`, `docker pull`) because Cloud NAT is required.
2. **Watchdog False Positives**: Idle watchdog must not power off `ubuntu-dev-vm` while an active SSH session or interactive agent task is running.
3. **Controller API Permissions**: `workstation-controller`'s service account must possess `compute.instances.stop` and `compute.instances.start` permissions.
4. **SSH ProxyJump Latency**: Jump routing over VPC (`10.128.0.2`) must achieve sub-millisecond hop latency.
5. **Crash Recovery**: If a batch job fails or crashes, the VM must still shut down cleanly rather than remaining stuck in a paid running state.

---

### Task 1: Controller Power & Management Script Upgrade

**Files:**
- Modify: `workstation-controller:/usr/local/bin/gcp-worker`
- Test: `ssh controller "/usr/local/bin/gcp-worker status"`

**Interfaces:**
- Consumes: Google Compute Engine metadata service account token (`http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token`)
- Produces: CLI commands `/usr/local/bin/gcp-worker {status,wake,sleep,restart,wait-ready}`

- [ ] **Step 1: Test existing gcp-worker functionality on controller**
Run: `ssh controller "/usr/local/bin/gcp-worker status"`
Expected: Output showing `ubuntu-dev-vm: RUNNING`

- [ ] **Step 2: Upgrade `/usr/local/bin/gcp-worker` to support `sleep` (`POST .../stop`), `wait-ready`, and clean exit codes**
Add action handlers for:
- `sleep`: calls `https://compute.googleapis.com/compute/v1/projects/boatable-prod-20261003/zones/us-central1-a/instances/ubuntu-dev-vm/stop`
- `status`: returns state string and exits 0
- `wake`: calls `start` if `TERMINATED`, waits or returns
- `wait-ready`: polls status until `RUNNING` and port 22 responds on `10.128.0.2`

- [ ] **Step 3: Verify upgraded `gcp-worker` actions**
Run: `ssh controller "/usr/local/bin/gcp-worker --help && /usr/local/bin/gcp-worker status"`
Expected: Clean help output and status confirmation without errors

---

### Task 2: Workstation Auto-Sleep Watchdog

**Files:**
- Create: `ubuntu-dev-vm:/usr/local/bin/auto-sleep-watchdog.sh`
- Create: `ubuntu-dev-vm:/etc/systemd/system/auto-sleep-watchdog.service`
- Create: `ubuntu-dev-vm:/etc/systemd/system/auto-sleep-watchdog.timer`

**Interfaces:**
- Consumes: Active sessions (`who -u`), listening/established connections (`ss -t state established sport = :22`), process list for `codex`, `opencode`
- Produces: Automatic graceful shutdown (`systemctl poweroff`) after 45 minutes of zero active SSH sessions or active development processes

- [ ] **Step 1: Create the watchdog script `/usr/local/bin/auto-sleep-watchdog.sh`**
Implement logic:
- Check for established SSH connections on port 22 (`ss -H -t state established '( sport = :22 or sport = :2222 )' | grep -v '127.0.0.1'`)
- Check for active interactive shell or codex worker sessions
- If activity found, update timestamp `/var/run/last_activity`
- If no activity and `now - last_activity > 2700` (45 min), log shutdown message and execute `/bin/systemctl poweroff`

- [ ] **Step 2: Install systemd timer running every 5 minutes**
Install `auto-sleep-watchdog.service` and `auto-sleep-watchdog.timer` under `/etc/systemd/system/` and enable via `sudo systemctl daemon-reload && sudo systemctl enable --now auto-sleep-watchdog.timer`.

- [ ] **Step 3: Verify watchdog timer is active**
Run: `ssh gcp "sudo systemctl status auto-sleep-watchdog.timer"`
Expected: Active and running with next scheduled run in <= 5 minutes

---

### Task 3: Reallocate Lightweight Scheduled Watchers to Controller

**Files:**
- Create: `workstation-controller:/opt/pierce-watch/dbx_watch.py`
- Create: `workstation-controller:/etc/systemd/system/pierce-dbx-watch.service`
- Create: `workstation-controller:/etc/systemd/system/pierce-dbx-watch.timer`
- Modify: `ubuntu-dev-vm:~/.config/systemd/user/` (disable timers)

**Interfaces:**
- Consumes: Dropbox API / read-only metadata scripts
- Produces: Hourly background check running on controller instead of keeping 16GB dev VM awake

- [ ] **Step 1: Inspect and migrate `dbx_watch.py` and dependencies to controller**
Copy `/home/g8emiller245/legal-research-2026-10-25/pierce-oversight-runtime/dbx_watch.py` and configuration to `workstation-controller:/opt/pierce-watch/`.

- [ ] **Step 2: Enable hourly timer on controller**
Install `pierce-dbx-watch.service` and `pierce-dbx-watch.timer` on controller and start it.

- [ ] **Step 3: Disable 24/7 timers on `ubuntu-dev-vm`**
Run: `ssh gcp "systemctl --user stop pierce-dbx-watch.timer boatable-dc-watchdog.timer && systemctl --user disable pierce-dbx-watch.timer boatable-dc-watchdog.timer"`
Verify: `ssh gcp "systemctl --user list-timers"` no longer shows 30s or hourly pollers.

---

### Task 4: Reallocate Heavy Daily Jobs to Controller Batch Orchestrator

**Files:**
- Create: `workstation-controller:/usr/local/bin/batch-orchestrator.sh`
- Create: `workstation-controller:/etc/systemd/system/gcp-batch-property-jobs.service`
- Create: `workstation-controller:/etc/systemd/system/gcp-batch-property-jobs.timer`
- Modify: `ubuntu-dev-vm:~/.config/systemd/user/` (disable daily timers)

**Interfaces:**
- Consumes: `/usr/local/bin/gcp-worker wake`, `ssh -i ~/.ssh/id_ed25519_gcp g8emiller245@100.70.84.79`, `/usr/local/bin/gcp-worker sleep`
- Produces: Daily 03:00 AM wake -> run scraper -> sleep orchestration

- [ ] **Step 1: Create batch orchestrator on controller**
Write `/usr/local/bin/batch-orchestrator.sh`:
- Runs `/usr/local/bin/gcp-worker wake`
- Waits for SSH readiness on `10.128.0.2`
- Dispatches property market script via SSH
- Dispatches housing market runner via SSH
- Executes `/usr/local/bin/gcp-worker sleep`
- Has trap to ensure sleep is called even if scripts fail

- [ ] **Step 2: Configure daily timer on controller**
Schedule `gcp-batch-property-jobs.timer` for `03:00 UTC` daily.

- [ ] **Step 3: Disable internal timers on `ubuntu-dev-vm`**
Run: `ssh gcp "systemctl --user stop mn-property-market.timer housing-market.timer && systemctl --user disable mn-property-market.timer housing-market.timer"`

---

### Task 5: Mac Client Transparent SSH ProxyJump & Auto-Wake Integration

**Files:**
- Modify: `/Users/pat/.ssh/config`
- Create: `/Users/pat/.local/bin/gcp-wake` (or shell function)

**Interfaces:**
- Consumes: Local SSH client, `controller` host
- Produces: `ssh gcp` command that automatically jumps through controller to `10.128.0.2` (VPC private IP) and `gcp-wake` command

- [ ] **Step 1: Update `~/.ssh/config` for ProxyJump**
Configure:
```ssh
Host gcp gcp-work gcp-work-private
  HostName 10.128.0.2
  User g8emiller245
  ProxyJump controller
  IdentityFile ~/.ssh/id_ed25519_gcp
  IdentityFile ~/.ssh/google_compute_engine
  IdentitiesOnly yes
  HostKeyAlias pat-gcp-workstation
  StrictHostKeyChecking yes
  ForwardAgent no
```

- [ ] **Step 2: Create `gcp-wake` CLI helper script**
Install `/Users/pat/.local/bin/gcp-wake`:
```bash
ssh controller "/usr/local/bin/gcp-worker wake"
```

- [ ] **Step 3: Test ProxyJump connection**
Run: `ssh gcp "hostname; whoami"`
Expected: Successful direct connection to `ubuntu-dev-vm` via internal VPC hop (`10.128.0.2`) with sub-millisecond transit.

---

### Task 6: Detach Public IP from `ubuntu-dev-vm` & Final Validation

**Files:**
- Modify: GCP Compute Engine network interface configuration for `ubuntu-dev-vm`

**Interfaces:**
- Consumes: `gcloud compute instances delete-access-config`, `gcloud compute addresses delete`
- Produces: Workstation with zero public IP addresses, shielded inside private VPC

- [ ] **Step 1: Test outbound Cloud NAT on `ubuntu-dev-vm`**
Run: `ssh gcp "curl -sI https://www.google.com | head -n 1"`
Expected: `HTTP/2 200` or `HTTP/1.1 200 OK`

- [ ] **Step 2: Detach public IP from `ubuntu-dev-vm`**
Run: `gcloud compute instances delete-access-config ubuntu-dev-vm --zone=us-central1-a --access-config-name="external-nat"`
Release static IP if no longer needed: `gcloud compute addresses delete ubuntu-dev-vm-static-ip --region=us-central1 --quiet`

- [ ] **Step 3: Verify end-to-end connectivity**
Run: `ssh gcp "hostname; whoami; ip addr show dev ens4"`
Expected: Successful SSH connection via `controller` ProxyJump; VM has internal IP `10.128.0.2` and no public IP.
