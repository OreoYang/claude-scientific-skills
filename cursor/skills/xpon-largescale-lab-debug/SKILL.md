---
name: xpon-largescale-lab-debug
description: >-
  Log in and read-only debug on EXS1610 Large Scale lab (APPS_LS jump 10.254.24.224,
  OLT lscale 10.10.10.3, serial S220Z31018428). SSH, BAL example_user_appl, journalctl,
  sysrepocfg, dev_mgmt_daemon health. Use for largescale, lscale, 1024 ONU, APPS_LS,
  or GPON/XGS large-system discovery.
version: 1.0.0
---

# XPON Large Scale Lab — Login & Read-Only Debug

Large-scale performance lab (1024 ONUs). Agent work is **read-only** on the OLT unless the user explicitly approves config or `systemctl start/stop`.

**Wiki:** [Large Scale ONU Info](https://vecima.atlassian.net/wiki/spaces/PH/pages/137288846/Large+Scale+ONU+Info)

**Related:** `xpon-chicago-lab-debug` (smaller Chicago node); `xpon-coredump-debug` (support-info decrypt).

---

## 1. Environment

| Role | Host | Account | Notes |
|------|------|---------|-------|
| **APPS_LS jump** | `10.254.24.224` (OAM) | `root` / `nokia@` | SSH hop to OLT |
| **OLT node** | `10.10.10.3` | `root` / **no password** | Hostname `lscale`, SN `S220Z31018428`, prompt `root@lscale` |
| **Mgmt (platform)** | (per lab doc) | `root` / `vecima@` | User-provided; use when direct platform login is required |

Combo PON mapping (this rack):

- Even `pon_ni` → XGS; odd `pon_ni` → GPON.
- YANG `gpon.N` ↔ BAL odd `pon_ni = (N-1)*2 + 1` (e.g. `gpon.9` → `pon_ni` 17).
- GPON ONUs in wiki sit on physical PON13–PON16 (`gpon.13`–`gpon.16`, `pon_ni` 25–31).

---

## 2. Login paths

### 2.1 SSH via jump (preferred when mgmt IP is up)

```bash
ssh root@10.254.24.224    # password: nokia@
ssh root@10.10.10.3      # no password
```

One-liner from automation host (e.g. `sshpass` — **do not store passwords in repo files**):

```bash
sshpass -p 'nokia@' ssh -o StrictHostKeyChecking=no root@10.254.24.224 \
  "ssh -o StrictHostKeyChecking=no root@10.10.10.3 '<read-only-cmd>'"
```

### 2.2 Serial console (when jump → `10.10.10.3` fails)

Symptoms: `ping` loss, `No route to host`, empty `ip -4 addr` on OLT.

- Use lab **Minicom** / USB serial (`ttyACM0`, 115200 8N1).
- Prompt: `root@lscale` on `ttyS0`.

### 2.3 After login — health check

```bash
hostname; uptime
systemctl is-active dev_mgmt_daemon netconf-polt netopeer2 redis lag protocol-handler
ip -4 addr
ip route
```

**Critical:** PON/BAL requires `dev_mgmt_daemon` **active**. `netconf-polt` can be **active** while BAL is **inactive** (GPON discovery broken).

If BAL was stopped with `Quit` / `dev-mgmt-svc stop`, only restart when user approves:

```bash
systemctl start dev_mgmt_daemon
```

---

## 3. Read-only debug patterns

### 3.1 Journal (prefer narrow queries; avoid full-boot `journalctl | grep`)

```bash
journalctl -u netconf-polt.service -b --no-pager -o cat \
  -g 'Large system|Activating batch|hammer procedure|ONU_discovered|Failed to enable discovery' | tail -n 50

journalctl -u dev_mgmt_daemon.service -b --no-pager | tail -n 30
```

Large-system boot: `bbf-sys-discovery-ctrl` enables discovery in **8 PON / 60 s batches** when v-ANI count > 256. Failed `bcmolt_cfg_set` for one `pon_ni` is **not retried** in that batch pass.

### 3.2 Sysrepo (operational read)

```bash
sysrepocfg -X -d operational -x '/ietf-interfaces:interfaces-state/interface[name="gpon.9"]' -f json
```

BusyBox `head` may not support `-n`; use `head` without `-5` or pipe through `sed`.

### 3.3 BAL read-only (`example_user_appl`)

```bash
printf '/a/g object=pon_interface pon_ni=17 state\n/a/g object=pon_interface pon_ni=17 discovery\n/a/g object=pon_interface pon_ni=17 number_of_active_onus\n' \
  | /opt/bcm68620/example_user_appl
```

Use **get** paths only. Do **not** run `dev-mgmt-svc stop`, `systemctl stop dev_mgmt_daemon`, or image upgrade without user OK.

### 3.4 DBC

```bash
dbc -C help -A netconf   # single shot; may fail if DbgCli PTY in use
```

---

## 4. Agent rules on this lab

| Do | Do not |
|----|--------|
| `journalctl`, `sysrepocfg -X`, BAL `/a/g` gets, `sysrepocfg` export | `systemctl stop`, config edit, RAUC/swmgr, writing `/tmp` on OLT unless user asks |
| Narrow time windows (`--since` / `journalctl -g`) | Full-boot journal grep over SSH (slow; can coincide with mgmt drops) |
| Confirm `dev_mgmt_daemon` before blaming GPON software | Assume hammer on all ports (only odd GPON with ALCL in `discovered_onu_list`) |

---

## 5. Common failure modes (this lab)

| Symptom | Likely cause |
|---------|----------------|
| Jump SSH: `No route to host` to `10.10.10.3` | OLT mgmt has **no IPv4** (`ip -4 addr` empty); use **serial** or restore mgmt (`systemd-networkd`, `xpon-mgmt-*`, DHCP under `/run/dhcp/`) |
| `dev_mgmt_daemon` inactive, log: `terminated by 'Quit' command` | **Orderly stop** (`dev-mgmt-svc stop`), not coredump; find trigger in journal ±30 s around stop |
| GPON ports up, 0 `in-octets`, BAL 0 active ONUs | No upstream from ONUs (lab wiring) or BAL down; not per-PON deadlock |
| Hammer only on some odd GPON | Stuck unprovisioned **ALCL** in `discovered_onu_list` on those `pon_ni` only |

---

## 6. Support bundle (local)

On-demand archive naming: `support_*_S220Z31018428_sp-on-demand-*.tar.gz`. Decrypt with `xpon-coredump-debug` → `unpack_support.sh`. Journal in bundle is a snapshot time; live console may be newer.