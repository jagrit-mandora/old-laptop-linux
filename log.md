\# Old Laptop Project — Log



Raw, chronological log of work done. Informal — this gets cleaned up into

per-section README.md files later. Fill in actual dates as you go forward.

\## Phase 1 — OS install: Debian on the old 2012 laptop

\*\*Goal:\*\* minimal, no-GUI Debian install, to force CLI-first learning.


\- Downloaded Debian netinst ISO (small image, pulls packages live during install).

\- Verified ISO integrity via SHA256 checksum (`Get-FileHash` on Windows) against

&#x20; the official checksum published on debian.org before flashing — standard

&#x20; practice to avoid installing from a corrupted download.

\- Used \*\*Rufus\*\* to flash the ISO to USB (Windows machine).

\- Booted the old laptop via boot menu (F9).



\### Issue: corrupted install media

\- Mid-install, the Debian installer flagged an integrity problem

&#x20; ("install is not proper in pendrive").

\- Continued anyway — install later hung/stuck during base system installation.

\- \*\*Fix:\*\* aborted (hard power off), re-verified the ISO checksum (still good),

&#x20; re-flashed the USB via Rufus using a different USB port. Re-flash resolved it.

\- \*\*Lesson:\*\* a warning about install media integrity should not be ignored/skipped

&#x20; past — better to abort and re-flash immediately than continue and troubleshoot

&#x20; a potentially-corrupted install later.



\### Install choices

\- Chose plain text-based \*\*"Install"\*\* (not "Graphical install") at the boot menu.

\- At the Software Selection screen, deselected \*\*desktop environment\*\* entirely

&#x20; (no GNOME/Xfce/KDE) — kept \*\*SSH server\*\* and \*\*standard system utilities\*\*.

\- Connected the laptop via \*\*Ethernet\*\* (not WiFi) for the install — simpler and

&#x20; more reliable than WiFi, which would need extra firmware Debian doesn't ship

&#x20; by default on many older WiFi chipsets.

\- Install completed successfully on the second attempt. Landed on a plain

&#x20; text console login prompt — confirms no GUI installed, as intended.



\### Post-install verification

\- Confirmed no desktop environment present via:

&#x20; `dpkg -l | grep -iE 'gnome-shell|xfce4|plasma-desktop|gdm3|lightdm|sddm'`

&#x20; and checked for absence of an X server (`which Xorg`) — both came back clean.



\## Phase 2 — User account \& sudo



\- Initially logged in as `root` (not best practice for daily use).

\- Discovered a previously-created secondary user account had been forgotten.

\- Reset its password as root: `passwd <username>`.

\- Attempted to grant sudo access via `usermod -aG sudo <username>` — initially

&#x20; didn't take effect because the group change requires a \*\*fresh login session\*\*

&#x20; to be picked up (a live `su -` session can still carry stale group info).

\- Discovered `sudo` itself wasn't installed on this minimal install at all

&#x20; (`sudo: command not found`) — installed manually via `apt install sudo`.

\- Confirmed working with `groups` (shows `sudo` in the list) and `sudo whoami`

&#x20; (returns `root`).

\- \*\*Lesson:\*\* minimal netinst installs don't guarantee `sudo` is present —

&#x20; worth checking explicitly rather than assuming.



\## Phase 3 — SSH access \& hardening



\- Found the laptop's IP via `ip a` on the machine itself.

\- Connected from Windows via `ssh <username>@<laptop-ip>` (PowerShell's built-in

&#x20; SSH client).

\- Hardened SSH by disabling root login:

&#x20; - Edited `/etc/ssh/sshd\_config`, changed `#PermitRootLogin prohibit-password`

&#x20;   to `PermitRootLogin no`.

&#x20; - Applied with `sudo systemctl restart sshd`.

&#x20; - Verified: `ssh root@<ip>` now refused; `ssh <username>@<ip>` still works.

\- \*\*Note on safety approach:\*\* working directly at the laptop's console means

&#x20; local login is never at risk from an SSH config mistake — the "test in a new

&#x20; terminal window first" caution mainly matters when testing \*remotely\* from a

&#x20; separate machine, since local console access is unaffected by SSH settings.



\## Phase 4 — Networking: static IP / DHCP reservation



\- Confirmed the laptop uses the traditional Debian \*\*ifupdown\*\*

&#x20; (`/etc/network/interfaces`) networking system, not NetworkManager

&#x20; (`systemctl status networking` → `active (exited)`, which is normal/expected

&#x20; for this type of service).

\- Decided to pursue a \*\*router-side DHCP reservation\*\* (lower risk than editing

&#x20; `/etc/network/interfaces` directly) — ties a fixed IP to the laptop's MAC

&#x20; address at the router level.

\- Router is a \*\*JioFiber\*\* unit, model \*\*JCOW414\*\*.

\- Hit a snag logging into the router admin panel — sticker on the router only

&#x20; had \*\*WiFi SSID/password\*\*, not the separate \*\*router admin login\*\*

&#x20; (common point of confusion; these are two different credential sets).

\- Tried common defaults (`admin`/`admin`, `admin`/`Jiocentrum`) — didn't work.

\- Called Jio support (198) and obtained the actual admin password.

\- \*\*Follow-up (recommended, in progress):\*\* change the admin password away from

&#x20; the support-provided one to something unique, since default/support-issued

&#x20; passwords are often shared across many units of the same model.

\- DHCP reservation setup itself — in progress as of this log.



\## Phase 8 — Diagnostics run before continuing further



Ran a general health check pass on the machine before layering on more

services, given the rocky start (corrupted install media incident):

\- `smartctl` disk health check — required identifying the correct device name

&#x20; first via `lsblk` (initial attempts failed due to passing no device name).

\- `dmesg` / `journalctl -p 3 -xb` scan for recent kernel/system errors.

\- `free -h` for memory headroom check.

\- `memtester` for a basic RAM integrity test — first attempt

&#x20; (`sudo memtester 1000`) failed/hung due to missing the required second

&#x20; argument (pass count); corrected usage: `sudo memtester <size> <passes>`.

\- Learned to use `less` (arrow keys, space, `b`, `q`) for scrolling long

&#x20; terminal output reliably, after finding `Shift+Arrow`/`Shift+PageUp` scrollback

&#x20; wasn't consistently supported on the plain Linux virtual console being used.

\- Status: results of these checks not yet fully reviewed/recorded.



\## Phase 8 — Planned: hardware refurbishment



Not started yet. Planned phased approach, budget-dependent:



\*\*Phase A (first):\*\*

\- Thermal paste replacement

\- Back panel replacement

\- Hinge replacement

(grouped together since they likely share a teardown path/access point)



\*\*Phase B (later, budget permitting):\*\*

\- Fan replacement

\- Camera replacement

(camera involves separate disassembly — display bezel — noted as a distinct,

generally harder repair path than Phase A items)



\- Still need: exact laptop model number, and a model-specific teardown guide

&#x20; (iFixit or manufacturer service manual) before starting any disassembly.

\- Noted: worth checking current fan/thermal behavior (`lm-sensors` /

&#x20; `sensors`) before starting, to confirm whether fan should be bumped into

&#x20; Phase A if it's already showing signs of failure.



\## Phase 9 — Future / under consideration (not started)



Explored as potential next learning steps, not yet begun:

\- \*\*Arch Linux\*\* — manual install process, new package manager (`pacman`)

&#x20; to learn; most existing systemd/CLI knowledge transfers directly.

\- \*\*Void Linux\*\* — different init system (`runit` instead of `systemd`),

&#x20; meaningfully different service-management commands from everything learned

&#x20; so far; considered a good \*next\* step after Arch specifically because of

&#x20; this difference.

\- \*\*Gentoo\*\* — source-compiled packages (Portage/`emerge`); ruled out for this

&#x20; specific 2012 laptop due to impractically long compile times on older

&#x20; hardware; considered viable on a VM or more capable machine instead.

\- \*\*Linux From Scratch (LFS)\*\* — build a full system from source manually, no

&#x20; package manager at all; treated as a long-term capstone exercise, best

&#x20; attempted on a VM (faster iteration, zero risk to real hardware) rather than

&#x20; this laptop.



\---



\## Open items / not yet finished



\- \[#] Finish DHCP reservation on router (get exact range, pick/apply static IP)

\- \[#] Change router admin password away from Jio-support-provided default

\- \[ ] Finish Pi-hole install + verify dashboard/query blocking works

\- \[ ] Review results of Phase 7 diagnostics (SMART, memtester, dmesg/journalctl)

\- \[ ] Get exact laptop model number, find teardown guide

\- \[ ] Begin Phase A hardware refurb (thermal paste / back panel / hinge)

