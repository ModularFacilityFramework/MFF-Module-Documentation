# Fleet module: overview, access, configuration and machine setup

Module `fleet` (repository `MFF-Module-FLEET`): monitoring of the facility's machines, with actions on each Linux machine (upgrade and reboot, plus **Install NVIDIA driver** on machines with an NVIDIA GPU) and **Join fleet**, which puts Fleet's code on a Linux machine and sets up Munin. This describes commit `431ae56` (v0.1.26).

**Status:** `prod-mff-core` reported fleet 0.1.17 loaded in production on 28/11/2026 (0.1.18 is not deployed yet). On 27/11/2026 the machine scripts (`agent/`) from commit `1fad83e` were installed, checked, uninstalled and reinstalled on one machine. Two faults in the BeeGFS mount check were found there and fixed in `7781f89`. That fix has **not** yet been re-run on a machine; it has only been tested offline with fake mount tables. 0.1.19 is not deployed. 0.1.20 is not deployed. 0.1.22 is not deployed. 0.1.23 is not deployed. 0.1.26 is not deployed. Join fleet has not been run on a real machine.

## Pages
A machine may have a nickname (set on Settings). The cards, machine tabs, table, Settings and confirmations show the nickname first with the machine's name next to it; sorting and the Settings search use it too. The typed confirmation for a reboot is still the machine's name.

- **Summary:** a count per traffic light, and cards grouped into the sections Servers, GPU nodes, Storage, Workstations, Switches and Other, with problem machines first. The same data is also a sortable table. The title bar has **Refresh all**, which reads every machine again now; while it runs it shows how many are left. Each card of a machine that is read (all but Windows and shut-down ones) has its own **Refresh** button and the time of its reading ("Reading now…" while it is read). The table has a sortable "Read at" column; its rows have no Refresh button.
- **One tab per machine:** For a Linux machine (other types show health only; the buttons, identity card, port and usage charts are Linux only):
  - a title bar with two action buttons, labelled exactly `sudo apt-get update && sudo apt-get -y dist-upgrade && sudo apt-get -y autoremove` and `sudo reboot now`; between them, on a machine with an NVIDIA GPU only, the **Install NVIDIA driver** button (see "Install NVIDIA driver");
  - a Refresh button in the title bar that reads this machine again now, with the time the reading was taken;
  - an identity card, collected over SSH daily and with "Collect now", which needs only the read key on the server (also for a machine not yet verified);
  - live health, read only while the tab has focus;
  - the speed of the connected port;
  - usage charts, read from the Munin master's RRD files;
  - the action history.
  - below Reboot, a **Join fleet** button where needed (see "Join fleet"). The action history and Action log include its runs.
- **Action log.**
- **Settings:** the machine list (add, edit, remove) with each entry's type and section, a "Shut down on purpose" tick box, a storage device's NFS exports, "Mark checked", SSH verification, disc roles, and the traffic-light limits. Each machine has an optional "Munin address": when it is set, health is read from munin-node there. SSH always uses the machine's address.
- **Page Access.**

A Refresh button skips the short time for which a reading is reused (55 s on the Summary, 8 s on a machine tab). It never starts a second probe of a machine that is already being read: it takes that result. Pressing Refresh all while it runs, by anyone, joins the same pass. It refreshes health only, not the identity card or the usage charts. Windows and shut-down machines have no Refresh button.

Dates are shown day, month, year, through core's shared formatter (`coreApi.dates`; Fleet writes the same form itself on a core without it).

Page state and table sorting use core's helpers. A first start seeds the machine list from a bundled file (see the internal notes).

One-time corrections to an already seeded list are applied at the first start after an Update (see the internal notes). Updating needs core's own Update, which adds the column `fleet_machine.munin_address`. The Update to v0.1.15 adds the table `fleet_disk_role`. The Update to v0.1.16 adds the table `fleet_host_key` and five columns of `fleet_machine`. The Update to v0.1.17 adds the column `fleet_machine.nickname`. The Update to v0.1.18 adds the columns `fleet_machine.shut_down` and `fleet_machine.nfs_exports`.

## Machine types and Shut down
Each entry has a type, set on Settings. Only Linux machines are ever logged in to: the others have no upgrade or reboot buttons, no SSH key check and no identity card, and the server refuses those requests.

| Type | Health |
|---|---|
| Linux | munin-node (see "Traffic light") |
| QNAP storage | ping, its web page (ports 8080 or 443), and its NFS exports |
| Ping only (switches, management controllers such as iDRAC and iLO) | ping: OK or DOWN |
| Unidentified | ping, always grey: never amber or red |
| Windows | not read yet (grey) |

**NFS exports of a storage device** are judged from what the Linux machines report about their own NFS mounts (Munin plugin `fleet_nfs`) in readings less than an hour old; the device's exports are those entered on Settings, or those found mounted. An export that fails is WARNING; it is CRITICAL only if it fails on two or more machines and answers on none. While no machine reports an export, that check, and so the device, is UNKNOWN. So the exports stay unknown until `fleet_nfs` is installed on the clients.

**Shut down on purpose** (tick box on Settings) is for a machine that is off deliberately: grey SHUT DOWN, not pinged, read or logged in to, no buttons and no warnings. Unticking it switches back.

## Disc roles
Each disc (a mounted file system, as Munin's `df` reports it) has a role: **OS**, **cache** or **data storage**. Only OS and cache discs turn amber or red when they fill up, in space or in inodes. A data storage disc never does, however full: filling up is its purpose. SMART, RAID and BeeGFS mount checks are unchanged. Roles belong to mounted file systems, not to the physical drives on the identity card. The role is shown on the Summary cards, in three table columns (OS discs, Cache discs, Data storage; each lists its discs and sorts by the fullest) and on the machine tab's gauges and checks. File systems kept in memory (such as `/run` and `/dev/shm`) count as cache; cards and the table list them only when they are over the limit.

Default roles, applied in this order:
1. **Cache:** memory file systems, and mount points with `scratch` or `cache` in them, or `tmp`, `temp` or `swap` as a word.
2. **OS:** `/`, `/home` itself, and `/boot`, `/efi`, `/usr`, `/var`, `/opt`, `/root` with anything under them; also BeeGFS metadata and management targets (a path with `beegfs` and `meta`, `metadata`, `mgmt` or `mgmtd`), because a full one stops the file system.
3. **Data storage:** everything else, including BeeGFS storage targets and mounts, data arrays, `/srv` and folders under `/home/`.

**Settings → Discs** (on each Linux machine's row) changes the role of any disc, or returns it to the default. It lists the discs of the machine's last reading; a change is saved at once and applies to the lights without a new reading. It needs the "Settings" right.

## Traffic light
There are six states, each with its own colour, shape, symbol and word. In rank order: **SHUT DOWN** (grey, only for machines marked as shut down), **OK**, **UNKNOWN**, **WARNING**, **CRITICAL**, **DOWN**. UNKNOWN ranks above OK, so a machine without the Fleet Munin plugins shows grey.

A machine's light is that of its worst check, and the reason text is that check's.

- **DOWN** is only for a machine that gives no answer at all. A refused connection counts as an answer, and so does a reply to ping. For a Linux machine: if neither munin-node nor SSH accepts a connection, or it only answers ping, it shows WARNING; if SSH is open, or munin-node accepts but gives no data, it shows UNKNOWN. A Ping only device that answers ping is OK. A QNAP device that answers is WARNING if it does not answer ping or its web page does not answer. An unidentified device is always grey (UNKNOWN), never DOWN. DOWN is shown only while the reading is less than 5 minutes old; an older "no answer" is grey: "No answer when last read (<time>); not read since".
- **Not yet checked:** a machine that answers is UNKNOWN (grey), or WARNING (amber) if a check found something, never red. An unchecked machine that gives no answer is DOWN; its reason reads: `Not checked yet (<that note>). No answer since <time>.` The note is the machine's "Not checked yet, because…" field on Settings.
- Windows machines are grey.
- A machine whose monitoring is switched off in Settings ("Monitored" unticked) is grey (UNKNOWN). A powered-off machine gives no answer and is DOWN, unless it is marked as shut down or is unidentified.
- A checked machine with a critical fault is still CRITICAL (red).

There is no background health timer. Machines are read while a Fleet page has focus: besides the Summary and machine tabs, the tab list on any Fleet page starts reading the machines whose result is more than about a minute old (only for users with the Summary or Machine tabs right).

Default limits (changed on Settings):

| Check | Warning | Critical |
|---|---|---|
| Load per CPU thread | 1 | 2 |
| Memory | 90 % | 95 % |
| OS and cache disc space and inodes | 85 % | 95 % |
| CPU and GPU temperature | 80 °C | 90 °C |

- **Also critical:** failed systemd services, degraded RAID, a failed SMART test, a missing BeeGFS mount.
- **Also warning:** pending updates, a reboot needed, RAID rebuilding, reallocated sectors, an expected NVIDIA GPU not reported.

Stale Munin history shows "No history since <date>".

## Verification
The buttons of a Linux machine work only once it is verified.

**With a recorded fingerprint** this is automatic, with no manual step. Fingerprints recorded at install, per expected hostname, are kept in table `fleet_host_key`, filled from `backend/data/seedMachines.json` (see the internal notes). At the first connection the machine must offer exactly that key, otherwise Fleet does not log in. Fleet then logs in with the read key and, if the machine reports the expected hostname, stores the key and marks the machine verified, with the time and "automatic". The record goes with the hostname, so renaming, re-adding or readdressing an entry does not drop it. If the records cannot be loaded at start-up, no new machine is verified.

**Without a recorded fingerprint** Fleet never trusts a key by itself, because a successful key login does not prove which machine answered (any SSH server can accept any key). Once the login and the hostname are right, the machine is blocked (buttons off) until someone with the "Settings" right has compared the offered fingerprint with the machine's own and accepted it on Settings → Verify. It is then verified under that person's name.

Fleet tries about 15 s after the backend starts, then hourly for unverified machines (a page showing the machine, or saving it on Settings, tries sooner, at most every 10 minutes per machine).

**A person is also needed when something is wrong:** another key than the recorded one, a changed key, or another hostname than expected. Every blocked machine, including one without a record, has a red warning on Settings and on the machine tab with the old and offered fingerprints (there is no old one where nothing was recorded or accepted). Someone with the "Settings" right accepts it on Settings → Verify, after comparing the offered fingerprint with the machine's own; for a wrong hostname, accepting also makes the reported name the expected one. A machine also unblocks if the stored key and expected hostname come back, or (hostname) if the expected hostname is corrected on Settings; a key that Fleet stored by itself must then also match the record for that name, otherwise a person accepts it. A changed key is never accepted automatically. It is noticed at the daily identity collection, with "Collect now" or "Verify now", and when a button fails on it. A refused login or no answer raises no warning: Settings shows the last attempt's message. Settings keeps the steps by hand (read host key, accept, Verify now).

At every start-up Fleet also re-checks keys that it stored by itself: one with no record, or differing from the record, is blocked at once until a person accepts it (v0.1.16 verified machines without a record). Keys accepted by a person are left alone.

## Join fleet
A green button below Reboot on the tab of every Linux machine that does not run this version of Fleet's code: never installed, wiped by a reinstall, an older copy, or a broken one (a part or a Fleet Munin plugin missing, or munin-node missing or silent). The reason is written under the button. Using it needs both the "Machine tabs" and "Settings" rights (it accepts a host key and installs as root); with only "Machine tabs" it is shown disabled. Not shown for shut-down, unmonitored or non-Linux entries. From 0.1.23 it is not offered for the entry of the MFF server itself (the Munin master): Fleet never joins it. There is no confirmation dialog: the button opens a form in the tab. The open form and the account name are remembered per user; passwords and the fingerprint tick are not. Join fleet also sets up Munin.

From 0.1.21 it is also offered on the machine's Summary card (under the "Reboot:" line) and in the table's Reboot column, where it opens the machine's tab with the form open. The same rights apply.

**What the machine needs:**
- Debian or Ubuntu with systemd, at the address in Settings, calling itself the "Expected hostname";
- its SSH server installed and running, with password login allowed (an installer may leave the server out);
- an account with a password that may use sudo. Without sudo (a Debian installed with a root password), also the root password, used with `su`;
- access to its package sources (apt);
- munin-node's port open to the MFF server if it runs a firewall.

**What the server needs** (set up once): both Fleet keys, `MODULE_FLEET_READ_KEY_PATH` and `MODULE_FLEET_ACTION_KEY_PATH`, plus `ssh`, `ssh-keygen`, `ssh-keyscan` and `tar`. How the keys must be set up: see the internal notes.

**What it does** (each step is shown live in the output):
1. Pins the SSH host key. A key Fleet already trusts (accepted by a person, or matching the recorded fingerprint) is used as it is. Any other, as after a reinstall, is shown with the command that prints it on the machine; the run starts only after the person ticks that it is the same. No password is sent before that.
2. Logs in, checks hostname and system, and finds a way to root (root login, sudo, or su). A problem here stops the run with nothing changed.
3. Copies `agent/` to a new private folder in the machine's `/tmp`, removed afterwards.
4. Installs Fleet as root: runs `agent/join-root.sh fleet` as root in its own systemd unit `fleet-join`, so a lost connection cannot leave apt half done (log `/var/log/fleet/join.log`): installs missing packages (`smartmontools`, `dmidecode`, `pciutils`, `sudo`, `iproute2`, `munin-node`), runs `install.sh`, which starts the services. It changes no firewall or sshd settings; its only warning is about sshd's `AllowUsers`/`AllowGroups` (the warning about an active ufw firewall belongs to step 6). It refuses while an upgrade runs; the refusal also covers step 6's run. This step no longer touches `munin-node.conf` itself.
5. Checks the two Fleet accounts from the server; the machine is then verified.
6. Munin, with its own result line, "Munin: OK" or "Munin: NOT complete" with the reason:
   - on the machine (`agent/join-root.sh munin`, log `/var/log/fleet/join-munin.log`): installs munin-node if needed, allows the MFF server in `munin-node.conf` (between `# fleet-join` markers, original kept as `.fleet-orig`), switches on the usual plugins by name (`cpu`, `df`, `df_inode`, `diskstats`, `entropy`, `forks`, `interrupts`, `irqstats`, `load`, `memory`, `netstat`, `open_files`, `open_inodes`, `proc_pri`, `processes`, `swap`, `threads`, `uptime`, `users`, `vmstat`; `if_` and `if_err_` for each physical network port), enables and restarts munin-node, and warns about an active ufw firewall;
   - on the Munin master (see "Munin master"): adds the machine unless it is listed already;
   - a separate check: the master connects to the machine's munin-node.
7. Reads its health from munin-node.

From 0.1.23, before anything is installed: if the machine cannot look up its own name (`sudo: unable to resolve host`), the name is added to its `/etc/hosts` (as `127.0.1.1`). A name that resolves is left alone. The Munin step needs no Fleet entry for the master, and so no joined or verified one.

The result is "Succeeded", "Failed" (with the reason; "Installed, but ..." if a final check fails) or "Result unknown" (connection lost or no end after 30 minutes). Running it again is safe. A failure up to step 4 stops the run. Later ones do not: the result is "Failed", "Installed, but ..." with every reason. Success reads "Fleet is installed on the machine and works. Munin: ...".

**Passwords** are typed for each run, held in memory for that run only, and never stored or logged.

**Which copy is current:** `install.sh` writes a sum of the installed files to `/usr/local/lib/fleet/version`; the identity collection reads it (daily, and "Collect now"). A copy installed before 0.1.19 has none, so after this Update **every installed machine offers Join fleet** until it is joined or installed again from this version (after the next identity collection it shows current).

**Windows** cannot be joined: Fleet does not support Windows yet.

## Munin master
The master is the computer the MFF server runs on. Fleet works on it directly: no Fleet entry, no SSH, no Fleet code installed there. The MFF backend adds a machine to `/etc/munin/munin-conf.d/fleet.conf` through a small helper that an administrator installs once, by hand, on that server (see the Fleet repository's README); a join never installs it. While something is missing, Join fleet installs everything else and its result says exactly what is missing. The check that the master reaches the machine's munin-node is run on the server too. Entries written by hand are never changed: a machine already listed by name or address is reported as listed, a name listed with another address is reported as a conflict, and "update no" is reported. Where the master lists a machine under another name, the output says to set "Munin name" in Settings to it. New graphs appear after the master's next runs (every 5 minutes).

## Install NVIDIA driver
A button with the other action buttons of a Linux machine, between upgrade and reboot, shown only when the machine has an NVIDIA GPU (none found, or hardware not read yet: no button). It is on only when the machine is verified, has this version of Fleet's code and is not on the latest driver; otherwise it is greyed, with the reason. It has the same confirmation and rights as upgrade ("Machine tabs"). Not run on a real machine or with a real NVIDIA file.

The installed and latest versions are shown by the button, in the identity card (GPUs) and on the Summary card. "Latest" is what NVIDIA's `latest.txt` for Linux x86_64 names (production branch).

**Needs:** HTTPS access to download.nvidia.com from the MFF server and from the machine; about 450 MB on the server and 1.5 GB free on the machine. There is nothing to set up.

**Steps** (shown in the tab and kept in the action history):
1. Asks the machine whether a driver can be installed, changing nothing.
2. Downloads the `.run` file to the server and checks NVIDIA's published SHA-256 (NVIDIA publishes no signature).
3. Copies it to the machine, checks it again there, installs kernel headers, build tools and DKMS, checks that the GPU is supported, blacklists nouveau and runs the installer silently with DKMS (log `/var/log/fleet/nvidia.log`; it carries on if the connection is lost).
4. Reads the machine again.

The result gives the version and whether a reboot is needed. Fleet never reboots by itself.

**It stops, with the reason, on:** a system that is not x86_64 Debian or Ubuntu; a driver installed from apt packages; Secure Boot on; a graphical session running (`sudo systemctl stop display-manager`); a program computing on the GPU; an upgrade, Join fleet or another driver installation running; too little disk space; a GPU that needs a legacy driver; a newer driver already installed. If nouveau cannot be unloaded, it asks for a reboot and then a second press. The GPU is checked for running programs only at the start, so hold back SLURM jobs.

## Access
There are two layers:
1. **Core's module gate:** it answers `404` to users other than developers and administrators until the module is granted at Setup → Preferences → Modules → Access.
2. **Fleet's own Page Access tab** (`summary`, `machines`, `log`, `settings`), enforced by the server with `403`.

Developers and administrators always have every page. There are no other special roles, and no machine has a special case.

**What a grant allows:**
- A role granted "Machine tabs" can press upgrade, Install NVIDIA driver and reboot.
- A role granted "Settings" can change machine addresses and accept SSH host keys.
- A user without "Machine tabs" sees summary cards that do not open.
- Refreshing needs no extra right. "Summary" allows Refresh all and the card buttons; "Machine tabs" allows the button on a machine tab.

## Configuration
All keys are optional and go in core's `.env` as `MODULE_FLEET_<KEY>`.

| Key (after `MODULE_FLEET_`) | Default | Meaning |
|---|---|---|
| `DB_CONNECTION_LIMIT` | 5 | Database connection limit |
| `READ_KEY_PATH` | | Private key of the read account; needed to verify a machine and to collect its identity; also needed for Join fleet |
| `ACTION_KEY_PATH` | | Private key of the action account; the buttons and Join fleet stay off without it |
| `SSH_READ_USER` | `fleetread` | Read account |
| `SSH_ACTION_USER` | `fleetact` | Action account |
| `SSH_PORT` | 22 | SSH port |
| `BIN_SSH` | `ssh` | `ssh` program |
| `BIN_SSH_KEYSCAN` | `ssh-keyscan` | `ssh-keyscan` program |
| `BIN_SSH_KEYGEN` | `ssh-keygen` | `ssh-keygen` program |
| `MUNIN_PORT` | 4949 | munin-node port |
| `MUNIN_DB_DIR` | `/var/lib/munin` | Munin master's data, read only |
| `BIN_RRDTOOL` | `rrdtool` | `rrdtool` program |
| `BIN_PING` | `ping` | `ping` program |
| `NVIDIA_URL` | NVIDIA's Linux x86_64 folder | Where the driver is taken from; https only |
| `NVIDIA_CACHE_DIR` | a private folder in the temporary directory | Where the server keeps the downloaded driver |
| `BIN_SUDO` | `/usr/bin/sudo` | Where `sudo` is on the MFF server |
| `MUNIN_HELPER` | see the Fleet repository's README | Where the Munin master's helper is on the MFF server |
| `WEB_PORTS` | `8080,443` | Ports where a QNAP device's web page may answer |
| `SEED_FILE` | | Another machine list for the very first start, for test systems |

The backend's OS user must be able to read the key files and `MUNIN_DB_DIR`, and to run `rrdtool` and `ping`.

## Security
- **Keys:** the private keys stay as files on the MFF host. Their paths and contents are never sent to the browser.
- **SSH:** run with an argument list (no shell), `-F /dev/null`, only the pinned host key, strict checking, and no agent or forwarding. With the Fleet keys, only fixed words are sent as commands; no command text comes from the browser. Only `nvidia` also takes data on standard input (a check request, or a driver version followed by NVIDIA's driver file). See the internal notes. Join fleet is the one exception: it logs in with a person's account and password, only to the pinned host key, and runs the installer.
- **Before the buttons work:** the machine must be verified (see "Verification").
- **Confirmation:** upgrade and Install NVIDIA driver need a confirmation. Reboot needs the exact machine name to be typed.
- **One at a time:** one action per machine at a time.
- **Logging:** every run and every refused attempt is logged. Join fleet runs and refused attempts are in the same log. The row is written before the command starts, and the module never deletes log rows. Command output is redacted, and the newest 1,000,000 characters are kept.
- **Backend restart during a run:** it records "Result unknown". The upgrade itself carries on in its own systemd unit (log: `/var/log/fleet/upgrade.log` on the machine).
- **Upgrade:** it is non-interactive and keeps existing configuration files.

## Machine setup (`agent/`)
Debian and Ubuntu only. An administrator runs it as root, or Join fleet does (through `join-root.sh`, which first installs missing packages and allows the server in `munin-node.conf`). Fleet never runs `uninstall.sh`. Linux only (no Windows yet). See "Status" at the top for what has been run on a machine.

Install:

```bash
sh install.sh --read-key "<pub>" --action-key "<pub>" --from "<address MFF connects from>"
```

- `--plugins-only` installs only the Munin plugins and the root-facts timer.
- `smartmontools`, `dmidecode`, `pciutils`, `sudo`, `iproute2` and `munin-node` must be installed first. The script stops and names any that are missing.

Remove:

```bash
sh uninstall.sh
```

It refuses while an upgrade is running. It keeps the packages, the munin-node configuration and `/var/log/fleet`. It leaves the NVIDIA driver and the nouveau blacklist. From 0.1.23 it does not touch the Munin master's helper.

From 0.1.23 `fleet-munin-check` is not installed on machines: it and the helper are in `agent/munin-master/` and are for the MFF server only (see "Munin master").

**What the install adds:**
- The script `agent/bin/fleet-nvidia` is installed by `install.sh` (from 0.1.22). Because `agent/` changed, every machine offers Join fleet again after this update.
- The file `/usr/local/lib/fleet/version` (see "Join fleet"). `--plugins-only` does not write it.
- The accounts `fleetread` (no sudo) and `fleetact`. There are no passwords. The `authorized_keys` files are root-owned, with `restrict`, `from=` and the forced command `/usr/local/sbin/fleet-dispatch`.
- Narrow sudo rules for the action account, covering only the upgrade, the NVIDIA driver installer and the reboot; see the internal notes.
- A `fleet-rootfacts` systemd service and timer.
- The Munin plugins `fleet_updates`, `fleet_reboot`, `fleet_services`, `fleet_raid`, `fleet_temps`, `fleet_netlink` and `fleet_nfs`. `fleet_gpu` is added only where `nvidia-smi` exists. `fleet_nfs` is added only where there are NFS mounts (it reports whether each is mounted and answering, 5 s limit per mount, all at once), `fleet_mounts` only with BeeGFS. A machine set up before `fleet_nfs` existed needs `sh install.sh --plugins-only` again from this version. `fleet_nfs` has only been tested offline with fake mount tables. The BeeGFS mount check matches every mount type starting `beegfs` (a local build shows, for example, `beegfs7-7`).
- Debian 13 starts munin-node with `ProtectHome=yes`, which hides `/home`, `/root` and `/run/user` from plugins. Only where a BeeGFS or NFS mount is in one of those, `install.sh` adds `/etc/systemd/system/munin-node.service.d/fleet.conf` with `ProtectHome=read-only`, so munin-node plugins on that machine can see those folders read-only. `uninstall.sh` removes it.

**By hand:** (the "install these packages first" and "munin-node must allow the MFF server" notes apply to a manual install; Join fleet does both (allowing the MFF server in its Munin step). `AllowUsers`/`AllowGroups` stays manual.)
- If `sshd` uses `AllowUsers` or `AllowGroups`, add both accounts.
- munin-node must allow the MFF server. If it does not, add a `cidr_allow` line in `/etc/munin/munin-node.conf`.

Not tested with `sudo-rs`.
