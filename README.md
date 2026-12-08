# Keepwell

> [!IMPORTANT]
> **Archived.** I've moved from Omarchy to NixOS, so Keepwell is no longer maintained: no new releases, fixes (security fixes included) or support. The code stays here for anyone who wants to fork it.

[![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/keasbeexd) [![Sponsor on GitHub](https://img.shields.io/badge/Sponsor_on-GitHub-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/keasbeexd)

Security, privacy and system care for Omarchy, in one window and in plain
language. Every colour the window draws comes from your active Omarchy theme.

<img src="docs/logo.svg" width="96" alt="Keepwell's shield with a check mark, in 16 EGA colours">

![Keepwell's window open on its Privacy section, with its shield in the Omarchy bar](preview.png)

Keepwell is for people new to Linux. It is a frontend and a coordinator, not
a toolkit: wherever a maintained tool already does the job (ClamAV, UFW,
arch-audit, Flatseal, Snapper...), Keepwell shows its state in plain language
and hands you to it. Firewall rules are the exception: Keepwell adds and
removes simple ones itself through `ufw`, because the graphical editors
can't open on Wayland. The full design is in
[docs/keepwell-spec.md](docs/keepwell-spec.md).

## Features

- **A shield in the bar**: a plain outline when all is well, a dot when
  something wants a look, an exclamation mark when something needs action.
- **Nineteen checks in three sections**: Privacy, Security and System Care,
  each check explained in plain words with the next step to take.
- **Quick checks by themselves**: at login and every hour, about a second,
  read-only. One notification when something newly needs attention.
- **Deep scans when you choose**: virus, secrets and dependency scans on a
  button or on a schedule you set (off by default), in the background at
  idle priority, skipped on battery if you like.
- **Every change shown first**: the exact commands appear before anything
  runs, a terminal opens only for steps that need your password, and a
  snapshot is offered before installs.
- **Privacy settings you can undo**: block telemetry hosts, drop backup DNS
  and connection checks, use a private network identity, send Do Not Track,
  apply a Chromium privacy policy. Each is undone from the same place.
- **Cleanup to the Trash**: caches, activity traces, unclaimed app folders
  and broken launchers are moved to the Trash, never deleted outright; old
  packages and journals through `paccache`, `pacman` and `journalctl`.
- **Firewall rules in the window**: allow a port or remove rules from the
  Firewall check, with the same confirm step and visible terminal.
- **Accept what you've weighed**: review and accept a known vulnerability,
  a vulnerable dependency, a possible secret, a program outside updates or
  a service you expect to fail. It stays listed, greyed out, and stops
  raising the check or sending notifications until it changes.
- **Optional tools on request**: arch-audit, ClamAV, UFW, gitleaks,
  osv-scanner and Flatseal install only when you ask. Without them
  the check says "not installed".
- **Theme-native, keyboard-driven**: colours, fonts, spacing and rounding
  from your Omarchy theme, status by shape and word rather than colour
  alone; `j`/`k`/`h`/`l`/`Tab`/`Enter` work throughout.

## Install

```bash
omarchy plugin add https://github.com/keasbeexd/omarchy-keepwell.git --enable
```

The bar icon lands on the right of the bar; move it with
`omarchy bar move keasbeexd.keepwell --section <left|center|right>`.
Click it (or run `omarchy-shell keepwell toggle`) to open the window.

## What it looks like

- A shield in the bar: a plain outline when all is well, a dot when something
  wants a look, an exclamation mark when something needs action.
- Click it (or run `omarchy-shell keepwell toggle`) to open the window:
  Privacy, Security and System Care in a rail on the left, a one-line summary
  of the section, the list of checks, and the selected check explained.

Status is shown by shape and word, never by colour alone, so it reads the same
under every theme:

| State   | Shape          | Word    |
|---------|----------------|---------|
| Act now | octagon ✕      | ACT NOW |
| Review  | triangle !     | REVIEW  |
| OK      | circle ✓       | OK      |
| Info    | circle i       | INFO    |
| Off     | dashed circle  | OFF     |

All colours, fonts, spacing and corner rounding come from the active Omarchy
theme.

### Keyboard

| Key           | Does                          |
|---------------|-------------------------------|
| ↑ ↓ / j k     | move through checks           |
| ← → / h l     | move through a check's actions|
| Tab / Shift+Tab | next / previous section     |
| Enter         | run the selected (or primary) action |
| R / F5        | Refresh: run every quick check again now |
| S             | Schedule: quick checks and the deep-scan schedule |
| M / D         | run / dismiss a missed scheduled scan |
| Esc           | leave the actions, then close |

## IPC

The plugin registers one IPC target, `keepwell`, with parameterless methods
only: `show`, `hide`, `open`, `close`, `toggle` open and close the window, and
`refresh` re-runs the read-only local check (a finished scan calls it, so the
result is already showing when you open Keepwell). Nothing else.

```bash
omarchy-shell keepwell toggle
```

## When checks run

**Quick checks** — every check in the window except the deep scans — need
no schedule: they're always on, running once every hour, and also:

- when the shell starts (at login), and **every hour** while you're logged
  in — arch-audit included (see Network);
- when you open the window, if the last result is more than a minute old
  (the local checks; arch-audit's last result is shown with its time);
- when you press **Refresh** (or **R** / **F5**) — always, however recent the last
  check, arch-audit included — after an action's terminal closes, and when
  a background scan ends.

They take about a second, only read, and change nothing. A check whose
command doesn't answer, or whose answer Keepwell can't read, shows
"Couldn't check this time" as something to review, never as fine or as an
optional check that is off. When a check newly
needs attention (Review or Act now), the shield changes and Keepwell sends
one notification for it — once, until it clears. This is the one thing
Keepwell does in the background without being asked, and it is local and
read-only apart from arch-audit's download.

**Deep scans** — the virus, secrets and dependency scans — run only when you
press their buttons, or on the schedule you choose (off by default; see
[Scheduled deep scans](#scheduled-deep-scans)). While one you started is
running and the window is open, Keepwell re-reads its state every 15
seconds so you see it end.

## What it reads and runs

All of it happens in one helper, `bin/keepwell-check` (Python, standard
library only), run as `/usr/bin/python3 -I -S`. Each command runs from an
absolute path with a fixed environment, in its own process group, under a
deadline and an output cap; the helper prints one JSON document of at most
64 KiB.

| Check | Reads | Runs |
|---|---|---|
| Software outside updates | names in `~/.local/bin`, `/usr/local/bin`, `~/bin`, `~/go/bin`, `~/.local/share/pipx/venvs`, `~/.local/share/uv/tools`, and `.AppImage` files in `~/Applications`, `~/AppImages`, `~/Downloads`; the first four bytes of each candidate (is it a compiled program?); `~/.cargo/.crates.toml`; the last AUR answer (`aur.json`) | `pacman -Qmq`, `pacman -Qo` (for candidates outside your home), the AUR request (see Network). Packages the AUR hasn't been asked about yet (before the first lookup, new since the last, or past the first 100) are listed as not checked, and the check doesn't say omarchy update covers everything until they have been |
| Firewall | `/etc/ufw/ufw.conf`, `/etc/default/ufw`, `/etc/ufw/user*.rules` | `systemctl is-enabled/is-active ufw` |
| Remote access | `/etc/ssh/sshd_config` and its `Include`d drop-ins under `/etc/ssh` (port, password and root login settings, parsed the way sshd does: `Keyword value` or `Keyword=value`, quoted arguments, the first value winning; a root-owned symlink into `/etc` or `/usr` is followed, as sshd does) and the options sshd is started with (`-o`, `-p`, `-f`; read as systemd's exact argument list, so `-o "PasswordAuthentication yes"` counts as one option). Each sshd that can be reached is worked out on its own, from its own command line: `sshd.service` when it is enabled or running, and when `sshd.socket` is, the per-connection `sshd@.service` it starts (on the socket's ports), both as a new connection gets it and as each connection unit loaded now (under `sshd@` and every name `sshd@.service` goes by, so an alias of another template is covered), and every other system service an `sshd` process is running from (found through `/proc/<pid>/comm` and `cgroup`; each is resolved, up to 20, and it makes SSH count as on, as does an `sshd` outside any system service), and the most open of them is shown. Ports add up the way sshd does it: every `Port`, or only `-p`'s, and a `ListenAddress` with a port uses only that one. Other sources: `/etc/ufw/user*.rules` (whether the SSH port is allowed); the number of keys in `~/.ssh/authorized_keys`. "Keys only" is shown only when everything sshd reads was accounted for. Any file Keepwell can't read (a `Match` block in it would override the global settings, however early they were set), an `Include` Keepwell doesn't follow, `-f` or a `Match`/`Include` given with `-o`, sshd started through another program, an `sshd.socket` that starts some other service or listens in a way Keepwell doesn't read, systemd settings for single connections (any `sshd@…` entry, or one under an alias's template name, in systemd's unit folders other than the template and its `.d`, since one for a connection not yet started can't be checked), an `sshd` running outside a system service, more than 20 other services running sshd, or a `/proc` that hides other users' processes or lists them without letting them be read (`hidepid=2` or `hidepid=1`; any process listed but not readable counts, only one that ended while being read is skipped) (then SSH units that are off show "SSH looks off; Keepwell couldn't see every running program", not "No remote login running"), an environment variable on its command line (except in the value of a setting Keepwell doesn't report), or a `Match` block (`Match All` included) that allows passwords or changes root login makes it "couldn't confirm keys only". If `systemctl` gives no answer, the check says it couldn't check | `systemctl is-enabled/is-active sshd.service sshd.socket`, `busctl` `LoadUnit` and the `ExecStart` property of `sshd.service` and `sshd@.service`, and `Accept`, `Listen` and `Triggers` of `sshd.socket`, the `Id` and `Names` of `sshd@keepwell-probe.service`, `ListUnitsByPatterns` for each template name, `/proc/<pid>/comm` and `/proc/<pid>/cgroup`, `systemd-analyze unit-paths` |
| Known vulnerabilities | the last result Keepwell saved (`audit.json`, below) | `arch-audit` (hourly and when you ask — see Network); `busctl get-property … NetworkManager Metered` |
| Antivirus | modification times in `/var/lib/clamav`; the newest of Keepwell's scan logs; the files you marked as not a threat (`av-allowed.json`), each hashed again to check it hasn't changed | `systemctl is-enabled/is-active clamav-freshclam`, `systemctl --user is-active keepwell-clamscan`, `crontab -l` |
| Secrets in your code | the last scan summary (`gitleaks.json`) | `systemctl --user is-active keepwell-gitleaks` |
| Dependency vulnerabilities | the last scan summary (`osv.json`) | `systemctl --user is-active keepwell-osv` |
| System updates | the last 1 MiB of `/var/log/pacman.log` | — |
| Camera & microphone | — | `pw-dump` |
| Browser telemetry | `~/.config/chromium/Local State`, `~/.config/chromium/Default/Preferences` (three keys); the names (`/proc/<pid>/comm`) of your own processes, to see whether Chromium is running | — |
| Browser privacy policy | `/etc/chromium/policies/managed/*.json` | — |
| Network privacy | `/etc/hosts`, `/etc/avahi/avahi-daemon.conf`, whether `/etc/systemd/resolved.conf.d/no-fallback.conf` and `/etc/NetworkManager/conf.d/90-black-ops-*.conf` exist, whether `~/.local/state/omarchy-black-ops` exists | `systemctl is-active systemd-resolved NetworkManager avahi-daemon`, `systemd-analyze cat-config systemd/resolved.conf`, `NetworkManager --print-config`, `systemctl --user show-environment` (only `DO_NOT_TRACK` and `DEBUGINFOD_URLS` are kept) |
| Data from your apps | `~/.config/Code/User/settings.json` (one key) | — |
| Activity traces | counts in `~/.local/share/recently-used.xbel`, `~/.bash_history`; size of `~/.cache/thumbnails` | — |
| App permissions | — | `flatpak list --app` |
| Cleanup | size of `~/.cache`, of the developer caches outside it (see Moving things to Trash) and of `~/.local/share/Trash/files`; names and sizes in `/var/lib/systemd/coredump` (the folder is readable without root, the dumps aren't) | `paccache -d` (dry run), `pacman -Qtdq`, `pacman -Qi`, `journalctl --disk-usage` |
| Snapshots | `/etc/snapper/configs/root` (how many are kept) | `systemctl is-enabled limine-snapper-sync`; `journalctl -u limine-snapper-sync -g CREATE,ISDIR -n 1` — the snapshot list is root-only, but the boot-menu sync service logs each new snapshot's number, and the journal is readable without root |
| Unclaimed files | names in `/usr/bin`, `~/.local/bin`, `~/.local/share/mise/shims`, `~/.var/app` and the desktop-entry folders; `.config/<name>` and `.local/share/<name>` mentions in Omarchy's own text files under `/usr/share/omarchy` (at most 24 MiB read, cached); modification times inside candidate folders; the `[Desktop Entry]` group of your `.desktop` files in `~/.local/share/applications` and `~/.config/autostart` (64 KiB each) | `pacman -Qq`, `systemctl --user show-environment` (only `PATH` is kept) |
| Disk usage | free space on `/` | — |
| Failed services | — | `systemctl list-units --state=failed --output=json` and the same with `--user` (unit name and description only). If either doesn't answer with a list, the check says it couldn't check rather than "all services are running" |

Files in your home are opened without following symlinks, checked to be
regular files you own, and read only up to a size limit. Directory sizes
never follow symlinks and stop at an entry and time budget.

### Network

The Keepwell window makes no network requests. These things it starts do:

- **Known vulnerabilities** runs `arch-audit`, which downloads Arch's public
  security list (about 900 KB) from `https://security.archlinux.org`:
  at login, **every hour** while you're logged in, and when you press
  **Check now**, **Check again** or **Refresh**. The hourly run is skipped on
  a connection NetworkManager marks as metered (the last result stays, with
  its time); if the tracker can't be reached, the last result stays, marked
  "couldn't refresh". Roughly 20 MB a day on an unmetered connection.
- **Software outside updates** asks the AUR which of your foreign packages
  (`pacman -Qm`) it still has: one HTTPS request to
  `https://aur.archlinux.org/rpc/v5/info` carrying only those package names
  (`curl -q --proto =https --max-redirs 0 --max-time 10 --max-filesize 1048576`).
  The hourly run asks at most every six hours and never on a metered
  connection; **Refresh** always asks. If the AUR can't be reached, the last
  answer stays.
- **Dependency vulnerabilities** runs `osv-scanner`, which sends your
  projects' dependency names and versions to Google's OSV.dev service, only
  when you press a scan button. Clicking a row opens its advisory on
  `https://osv.dev/vulnerability/<id>` in your browser.
- **Arch security tracker ↗**, and clicking a package under Known
  vulnerabilities, open `https://security.archlinux.org/` or that package's
  page (`/package/<name>`, which lists its CVEs) in your browser
  (`xdg-open`).
- Installs download from your Arch mirrors, and ClamAV's definition updates
  from ClamAV's servers, in the terminal after you confirm.

### What it writes

Changes to your system happen only through the actions below, after you
confirm (in a terminal when a step needs your password), or by moving what
you tick to the Trash. The
privacy settings are listed under [Removing](#removing).

Keepwell's own state lives in `~/.local/state/keepwell/`. Every path to it is
opened without following symlinks; the folder is kept at 0700 and its files
at 0600, written through a fresh temporary file and a rename.

| File | Holds |
|---|---|
| `pending.json` | the terminal Keepwell is waiting on (its Hyprland window address, the check and action), so a shell restarted meanwhile — `omarchy update` does that — still brings you back; removed when the terminal closes, ignored after a day |
| `audit.json` | the last arch-audit result you asked for: package names, severities, fix versions |
| `osv.json` | the last dependency scan: for each vulnerable library, the project and lockfile, the package and version, its vulnerability ids, CVEs, severities, one-line summaries and fixed versions |
| `gitleaks.json` | the last secrets scan: the folder, how many repositories, and for each finding only the repository, file, line, rule name and commit — never the secret |
| `clamav/*.log` | ClamAV's scan logs, the newest ten; they list the paths of any infected files, clamscan's summary, the paths of up to five files that weren't scanned and up to five names with control characters, how many files were deleted during the scan, up to three other messages from clamscan, and its exit status |
| `clamav/filelist-*.txt` | the paths of the files the last scan of that folder handed to clamscan; replaced by the next scan |
| `claims.json` | the names the unclaimed finder treats as in use, rebuilt when pacman changes something |
| `unclaimed.json` | the age you chose for unclaimed folders, and the folders you told it to ignore |
| `av-allowed.json` | files the virus scan flagged that you marked as not a threat: each one's path, SHA-256 and the signature it matched |
| `accepted.json` | findings you accepted, per check: a 16-hex-digit key for each (see Accepted findings), nothing else |
| `schedules.json` | your deep-scan schedule: days, time, which scans, the battery rule (kept when you turn it off, so turning it on again starts from there) |
| `runs.json` | the last deep-scan run's time and one-line summary, and which missed run you were told about or dismissed |
| `aur.json` | the last AUR answer: when it was asked, which foreign package names were checked, and which the AUR no longer has |
| `progress-*.json` | while a background scan runs: when it started, how many files (or repositories) it has done and how many there are; removed when it ends |
| `alerts.json` | which checks you've already been notified about, so each new problem notifies once |

## Actions

Anything that installs software or changes the system goes through one
script, `bin/keepwell-run`, in three steps. Only actions with a step that
needs your password use a terminal; the rest run inside Keepwell:

1. **Confirm.** Keepwell shows what the action does and the exact commands,
   taken from `keepwell-run plan <action>` — the same table the terminal
   uses, so the dialog cannot show one thing and the terminal run another.
   Actions that install software offer a snapshot first.
2. **Run.** If no step uses `sudo` or an Omarchy command that asks for
   your password (Empty Trash, Update Flatpak apps, Show failed services,
   clearing only your own failed services, Do Not Track and debug symbol
   lookups on their own), the sheet's button says **Run** and
   `keepwell-run apply-here <action>` runs the same steps from Keepwell:
   nothing is read from a keyboard, each program is checked the same way,
   the first failure stops the rest, and the sheet shows what they printed
   when a step fails or the output is the point (failed services). It plans
   again first and runs nothing if the plan now needs root or differs in any
   way from the one the sheet showed (the sheet passes the plan's SHA-256
   digest).

   Otherwise the button says **Open terminal**: Keepwell steps aside and
   opens a floating terminal
   (`uwsm-app -- xdg-terminal-exec`, app-id `org.omarchy.terminal`) running
   `keepwell-run apply <action>`. It prints the commands again and waits for
   Enter; close the window to cancel. Each step runs from an absolute path
   after checking the program is a root-owned system file; the first failure
   stops the rest. Steps that need root use `sudo`, or an Omarchy command
   that calls it, so you type your password in the terminal — never in
   Keepwell. Nothing from the plugin's own directory runs as root.
3. **Back.** When the run ends, or that terminal window closes, Keepwell
   checks again and says what it found, on the same check.

| Action | Commands |
|---|---|
| Install arch-audit, gitleaks, osv-scanner, Flatpak and Flatseal, Disk Usage Analyzer | `omarchy pkg add <package>` |
| Install ClamAV | `omarchy pkg add clamav`, `sudo freshclam`, `sudo systemctl enable --now clamav-freshclam.service` |
| Turn on definition updates | `sudo systemctl enable --now clamav-freshclam.service` |
| Install UFW / Turn on the firewall | `omarchy pkg add ufw` (install only), `sudo ufw default deny incoming`, `sudo ufw default allow outgoing`, `sudo ufw enable` |
| Deny incoming | `sudo ufw default deny incoming` |
| Turn off the firewall | `sudo ufw disable` |
| Allow a port | `sudo ufw allow <port>/tcp` and/or `sudo ufw allow <port>/udp`. Keepwell accepts digits only, 1 to 65535 |
| Remove firewall rules | `sudo ufw delete <rule>` for each one ticked, built from the fields in `/etc/ufw/user*.rules`. A rule is listed only if every field matches ufw's own format; app, interface, routed and logged rules are left to `ufw` |
| Update Flatpak apps | `flatpak update -y --noninteractive` (omarchy update doesn't; no password, Flatpak's own policy allows signed updates) |
| Turn off SSH | `sudo systemctl disable --now sshd.service` (and `sshd.socket` when it is installed). An sshd started any other way is not touched; the Remote access check lists it under "Also running" and says so |
| Allow SSH keys only (offered once a key is in `~/.ssh/authorized_keys`) | writes `/etc/ssh/sshd_config.d/10-keepwell-keys-only.conf` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`), `sudo sshd -t` — if the test fails the file is removed again — then `sudo systemctl try-reload-or-restart sshd.service`. Open sessions stay open |
| Allow SSH passwords again | removes that file, `sudo systemctl try-reload-or-restart sshd.service` |
| Show failed services (reads only) | `systemctl [--user] status --no-pager --lines=15 -- <unit>` for each failed unit |
| Clear the failed list | `sudo systemctl reset-failed -- <system units>`, `systemctl --user reset-failed -- <your units>`; nothing is restarted |
| Update the system | `omarchy update` |
| Take a snapshot | `omarchy snapshot create` |
| Empty Trash | `gio trash --empty` (no password; also empties the Trash on other drives) |
| Clean up (you tick which) | `sudo paccache -r -k 3` (old versions, or `-k 1` for all but the newest), `sudo paccache -r -u -k 0` (downloads of removed packages), `sudo pacman -Rns -- <unused packages, listed>`, `sudo journalctl --vacuum-time=2weeks` |

The cleanup sheet measures each option first (`paccache -d`, `pacman -Qtdq`,
`journalctl --disk-usage`) and ticks only the safe ones; the commands update
as you tick, and exactly the ticked set runs.

### Privacy settings

**Network privacy → Choose what to turn on** opens one sheet for seven
settings. Each shows its cost; ticking turns it on, unticking undoes it, and
the commands are exactly the difference. Keepwell only ever adds or removes
its own marked lines and files. A setting Black Ops applied, or one you set
by hand some other way, is not offered.

| Setting | What Keepwell writes | Then runs |
|---|---|---|
| Block telemetry hosts | a block between `# BEGIN keepwell…` and `# END keepwell` in `/etc/hosts` (the 14 hosts to `0.0.0.0` and `::`) | `sudo resolvectl flush-caches` |
| No backup DNS servers | `/etc/systemd/resolved.conf.d/90-keepwell-no-fallback.conf` (`FallbackDNS=`) | `sudo systemctl try-reload-or-restart systemd-resolved` |
| No connection check | `/etc/NetworkManager/conf.d/90-keepwell-connectivity.conf` (`enabled=false`) | `sudo systemctl reload NetworkManager` |
| Private network identity | `/etc/NetworkManager/conf.d/90-keepwell-identity.conf` (stable per-network MAC, no DHCP hostname, IPv6 privacy addresses) | `sudo systemctl reload NetworkManager` |
| Don't announce this computer | in `/etc/avahi/avahi-daemon.conf`'s `[publish]` section: a `# keepwell:` marker line and `disable-publishing=yes` below it (an existing uncommented `disable-publishing` line is kept, commented as `#keepwell-was:`) | `sudo systemctl try-restart avahi-daemon` |
| No debug symbol lookups | `~/.config/uwsm/env.d/90-keepwell-debuginfod` (`export DEBUGINFOD_URLS=`) | `systemctl --user set-environment DEBUGINFOD_URLS=` |
| Send Do Not Track | `~/.config/uwsm/env.d/90-keepwell-do-not-track` (`export DO_NOT_TRACK=1`) | `systemctl --user set-environment DO_NOT_TRACK=1` |

**Browser telemetry → Apply privacy policy** installs
`/etc/chromium/policies/managed/keepwell-privacy.json` with 13 policies
(it is shown in full first); **Remove privacy policy** deletes it. They cut
what Chromium sends and leave Safe Browsing, leaked-password warnings and
updates alone. Keepwell 1.2.12 and earlier also set
`PasswordLeakDetectionEnabled` to false; if that older file is found, the
check says so and offers **Update privacy policy**, which writes the
current one.

Files under `/etc` are written with `sudo install … /dev/stdin <path>`, so
their contents go through standard input, never the command line, and are
shown before you press Enter. `/etc/hosts` and `avahi-daemon.conf`, which
belong to other packages, are rewritten through a fresh sibling file and a
rename; the dialog shows the exact change as a diff, and after the rename
Keepwell reads the file back and puts the original bytes back if it doesn't
match. Undoing removes exactly Keepwell's lines and restores the file as it
was.

### Background scans

Virus and secrets scans can take a long time, change nothing, and need no
root, so they don't use a terminal. Each runs as a transient user service
that is independent of the shell (a restart doesn't stop it), at idle CPU
and disk priority, one of each kind at a time:

```bash
systemd-run --user --quiet --collect --unit=keepwell-clamscan.service \
  --property=Nice=19 --property=IOSchedulingClass=idle \
  --property=ExecStopPost=/usr/bin/python3 -I -S <plugin>/bin/keepwell-run notify clamscan --since <start> \
  -- /usr/bin/python3 -I -S <plugin>/bin/keepwell-run clam-scan downloads|home
```

Inside that service, Keepwell first lists the regular files the scan will
reach into a private file list (symlinks are not followed; a file whose name
contains a control character, and a folder Keepwell can't open or read to
the end, are left out and counted), then runs
`/usr/bin/clamscan --infected --verbose --file-list=<list>` and counts its
`Scanning <file>` lines. Every two seconds it writes how far it has got to
`progress-clamscan.json`, which the window shows as a bar with an estimate of
the time left. clamscan's error output is read too, one line at a time (each
cut at 8 KiB), for the files it couldn't open and why. The per-file lines
are not kept: the log holds only the files found, clamscan's summary, and
the lines Keepwell adds after it: how many files and folders were left out,
the first five files that weren't scanned (with clamscan's reason) and the
first five names with control characters (written with `\xNN` escapes),
how many files were deleted while the scan ran, the first three other
messages from clamscan, and clamscan's exit status.

A home scan takes a long time, and files come and go while it runs (browser
profiles, editor swap files). A file deleted between Keepwell listing it
and clamscan reaching it has nothing left to scan, but clamscan still exits
2. So Keepwell checks every file clamscan reported as "No such file or
directory" again once clamscan is done: one that is really gone is counted
as deleted; one that is back (deleted and made again) or can't be checked
counts as not scanned. Exit status 2 counts as complete only when every
file behind it is really gone, clamscan reported no other error, none of
them was in `~/Downloads`, and no more vanished than 1% of the files scanned
(at least 100).

A scan only counts as clean when clamscan exited 0 or 1 (or 2 for deleted
files, as above), its summary reports no errors and nothing was left out. A
folder that couldn't be listed (its files never reach clamscan), a file
clamscan couldn't read or open (an unreadable file makes it exit 2 after a
normal summary), a file swapped for something it can't scan, a file in
Downloads deleted or renamed during the scan, an unexplained error exit or a
missing status shows the scan as incomplete in the check, the notification
and the deep-scan summary, never as "nothing found"; the check names the
files that weren't scanned. A file clamscan couldn't read is only counted
(clamscan doesn't say which one). The check also says how many files were
deleted while a scan ran. The secrets and dependency scans report progress
the same way, one repository at a time.

`--since` is the time the scan was started. The notification only reports a
result made after it: the scan's own log, which is created before anything
else, or a `gitleaks.json` or `osv.json` written by that run. A scan that
fails before it writes its result (for example, the file list can't be
written on a full disk) says it failed or stopped, and an earlier scan's
result is never announced as this one's.

- **Scan Downloads** scans `~/Downloads`; **Scan home folder** scans `~`,
  `~/.cache` included (tools such as mise and yay keep downloaded programs
  and build sources there), but skips `~/.local/share/Trash` and Keepwell's
  own logs. Nothing in the Trash runs unless it is restored, and a restored
  file is scanned by the next scan; files you move to the Trash from
  **Review found files…** would otherwise be flagged again. A home scan can
  take an hour or more.
- **Review found files…** lists what the last scan flagged. Tick a file to
  move it to the Trash, or mark it **Not a threat**: games and Wine ship
  Windows DLLs that sometimes match ClamAV's Windows signatures (DXVK is a
  known case). A marked file is still scanned, but Keepwell leaves it out of
  the check and the notification for as long as its SHA-256 is unchanged; if
  the file is replaced, it shows again. **Stop ignoring** on the check
  clears the list.
- **Scan home folder** (Secrets in your code) looks through your home
  folder; **Choose another folder…** opens a folder picker
  (`zenity --file-selection --directory`, shown through the desktop portal)
  while Keepwell steps aside. Keepwell finds git repositories up to four
  levels down, skipping hidden folders and dependency folders such as
  `node_modules`, at most 100, within 20 seconds, reading at most 2,000
  entries per folder. A folder it can't open, or a search that stops at one
  of those limits, is recorded with the result: the check, the notification
  and the deep-scan summary then say the scan was incomplete and what was
  left out, never "no secrets found". A symlinked folder is
  followed only if the folder it points to is yours (`~/Projects` linking to
  another drive is; a link into `/`, `/usr` or another account's files is
  not), and each real folder is visited once, so a link loop can't trap the
  search or carry it outside your files. It runs
  `gitleaks git --no-banner --redact --log-level error "--log-opts=--no-textconv --no-ext-diff" --report-format json --report-path - --exit-code 0 --timeout 300 -- <repo>`
  on each in the `keepwell-gitleaks` service, with git's user and system
  config turned off (`GIT_CONFIG_GLOBAL=/dev/null`, `GIT_CONFIG_SYSTEM=/dev/null`,
  `GIT_ATTR_NOSYSTEM=1`) so a repository's own diff drivers never run. At
  most 200 findings are kept; when there were more, the count says "at least". Only locations are kept (see
  `gitleaks.json` above).
- **Dependency vulnerabilities** works the same way (home folder by
  default, or **Choose another folder…**), in the `keepwell-osv` service:
  for each project found it runs
  `osv-scanner scan source -r --format json <project>`, which reads the
  project's lockfiles and asks Google's OSV.dev service about those
  dependency names and versions. Keepwell keeps, per vulnerable library, the
  worst severity (the group's CVSS score, else the advisory's own rating),
  the CVEs, a one-line summary and the versions that fix it, and suggests the
  version that fixes them all. It never changes a project.
- **Stop scan** runs `systemctl --user stop` on that service.
- When a scan ends (or is stopped), `keepwell-run notify` reads the result,
  sends one desktop notification that states it ("Downloads: nothing found,
  1,204 files checked in 12 s."), and calls `omarchy-shell keepwell refresh`.
  Keepwell deletes, moves or changes nothing it finds; infected files are
  listed for you to decide on.

### Accepted findings

Some findings are known and deliberate: a package you hold back, a test
key gitleaks flags, a library with no fix that your project needs, a
program you build yourself, a service your hardware has no use for. In
Known vulnerabilities, Dependency vulnerabilities, Secrets in your code,
Software outside updates or Failed services, **Review and accept…** opens
a sheet listing the check's findings, the accepted ones ticked: tick or
untick, then Save (↑↓ and Space or Enter from the keyboard, Ctrl+A for
all). An accepted finding stays in the check's list, greyed out and marked "accepted by
you", but it no longer counts toward the check's state, the shield, the
hourly notification, or the notification and deep-scan summary at the end
of a secrets or dependency scan (which say how many were accepted). Untick
it to bring it back.

Each finding is named by a key: the first 16 hex digits of a SHA-256 over
everything that describes it (`bin/keepwell_accept.py`), kept in
`accepted.json`. When the finding changes, its key does, and it shows
again as new:

| Check | The key covers |
| --- | --- |
| Known vulnerabilities | package, severity, fixed version, every CVE id (a new CVE or a released fix brings it back) |
| Dependency vulnerabilities | scanned folder, project, lockfile, package, version, every advisory id |
| Secrets in your code | scanned folder, project, file, line, rule, commit |
| Software outside updates | the program's name and folder, or the AUR package's name |
| Failed services | the unit, and whether it is yours or the system's |

At most 200 keys are kept per check, the newest. Nothing is sent to the
tools: arch-audit, osv-scanner and gitleaks still report everything, and
Keepwell leaves the accepted findings out of what it counts.

### Unclaimed app folders

pacman never installs into your home folder, so "owned by a package" says
nothing there. Keepwell instead suggests a folder when **nothing installed
claims its name** and **nothing in it has changed** for the age you choose
(3 months, 6 months — the default — 1 year or 2 years).

- Looked at: hidden entries directly in `~`, and entries in `~/.config` and
  `~/.local/share`. Never your own files (Documents and the like), never a
  symlink, never something you don't own.
- Claimed by: an installed package; a program in `/usr/bin`, `~/.local/bin`
  or mise's shims; a desktop app or Flatpak app; a folder Omarchy's own files
  mention or ship a default for (Omarchy creates folders for apps you may
  install later); or a standard desktop location (keyrings, Trash,
  autostart…). A name that starts like something installed, or that
  something installed starts like, counts as claimed — `hypr` by `hyprland`,
  `gtk-3.0` by `gtk3` — so the finder errs towards suggesting too little.
- A folder too large to look through completely within its budget (600
  entries, 8,000 overall, 4 seconds), or with anything inside that can't be
  read (a folder that can't be listed, an entry that can't be looked at),
  is never suggested, since something inside it may have changed recently.
- **Review…** lists each folder with its size and how long it has been
  untouched. Tick what to move to the Trash; **Ignore** never suggests a
  folder again (**Stop ignoring** on the check undoes that). A folder is
  moved only if it is still a candidate at that moment.

The same check finds **broken launchers**: your own app entries
(`~/.local/share/applications`, subfolders included, where Wine puts its
games) and autostart entries (`~/.config/autostart`) whose program is gone.
An entry is broken when its `TryExec` or `Exec` program can't be found in
your session's `PATH` or the usual program folders, when the Flatpak app it
runs isn't installed, or when the Wine folder it names (`WINEPREFIX`) is
gone. It errs the same way: entries hidden with `Hidden=true` (how you turn
off a system autostart entry), entries that run a shell (`sh -c …`) and
relative paths are never called broken. Age doesn't matter: a broken entry
does nothing however new it is. **Review broken launchers…** moves what you
tick to the Trash; an entry is moved only if it is still broken then.

### Scheduled deep scans

Off until you turn them on. **Schedule…** at the bottom of the left rail (or
**S**) explains the quick checks and sets the deep-scan schedule: which
scans — a virus scan of Downloads or your home folder, the secrets scan, the
dependency scan (each tool once it's installed) — the days of the week, the
time (30-minute steps), and whether to skip them on battery (on by default).
Saving writes two files and enables the timer, with no root and no terminal:

```
~/.config/systemd/user/keepwell-deep.timer     OnCalendar=Sat *-*-* 13:00:00
~/.config/systemd/user/keepwell-deep.service   ExecStart=/usr/bin/python3 -I -S <plugin>/bin/keepwell-run run deep --scheduled
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now keepwell-deep.timer
```

The schedule is checked with `systemd-analyze calendar` before anything is
written. Both files start with a `# Written by the Keepwell plugin` line;
Keepwell refuses to replace a file of either name that lacks it. Before
turning the schedule on or off it also asks systemd where it loaded each
unit from (`systemctl --user show -p FragmentPath`): a `keepwell-deep`
timer or service from any other file is left alone and the change is
refused, and only Keepwell's own timer counts as the schedule being on.
Turning the schedule off (`systemctl --user disable --now
keepwell-deep.timer`) deletes only files that have the marker.

A run starts the chosen scans one after another as the usual background
services (so their cards show progress and **Stop scan** works), waits for
them, saves a one-line summary and sends **one** notification — for example
"Virus scan of Downloads: nothing found; no secrets found." It never removes,
installs or changes anything.

The summary has one part for every scan the run was set to do, read only
from what that scan wrote after it was started (the same rule as `--since`
above; with both virus scans chosen, each is matched to its own folder's
log). A scan that couldn't start, was already running, lost its folder, was
still running after 12 hours, or stopped before it wrote its log or summary
is named as such ("virus scan of home folder failed: it stopped before it
could write its log"), never left out and never reported as clean. If the
summary can't be saved, the notification is still sent and says so.

**Missed runs.** If the computer is off, suspended or hibernating at the
scheduled time, the run doesn't happen late: a run that would start more
than 10 minutes after its time is recorded as missed instead. Keepwell then
raises the shield to Review, sends one notification, and shows a strip at
the top of the window — "The last scheduled deep scan (Sat 24 Oct, 13:00) was
missed. Next: …" — with **Run now** (**M**) and **Dismiss** (**D**).

### Moving things to Trash

App caches (folders directly inside `~/.cache`, thumbnails included),
developer caches, activity traces (the recent-files list, `~/.bash_history`,
`~/.cache/thumbnails`), unclaimed folders and broken launchers are cleared
without root or a terminal. A sheet lists every item with its size, nothing
ticked; what you tick is moved to `~/.local/share/Trash`, one item at a
time, so it can be restored from the Trash like anything else there. Keepwell
moves it itself rather than through `gio trash`: one rename between folders
opened without following symlinks, after a `.trashinfo` file reserves the
name, so the entry moved is the one just checked. An item on another drive
than your home isn't moved and is reported as not done. The space is freed when you empty the Trash
(**Empty Trash** on Cleanup, shown while the Trash holds something; that
step can't be undone, so it goes through the confirm sheet like the other
actions, and runs without a terminal since it needs no password). Items are named by id, never by path: a cache item
must be a plain name directly inside `~/.cache` that you own, traces and
developer caches come from fixed lists, unclaimed folders and broken
launchers must still be found at that moment, and a flagged file must still
be named in the newest scan log and be a file you own inside your home.

Developer caches are download caches their tool fills again when a project
needs them: npm (`~/.npm/_cacache`), Cargo (`~/.cargo/registry`,
`~/.cargo/git`), Maven (`~/.m2/repository`), Gradle (`~/.gradle/caches`),
bun (`~/.bun/install/cache`) and NuGet (`~/.nuget/packages`). Each must be a
folder you own, reached without a symlink. Caches already inside `~/.cache`
(pip, uv, yarn, Go's build cache) are under app caches. Go's module cache is
left out because its files are read-only, so emptying the Trash would fail
on it (`go clean -modcache` clears it), and pnpm's store because projects
hard-link into it, so moving it frees far less than its size says (`pnpm
store prune` clears it).

Crash dumps in `/var/lib/systemd/coredump` are counted on Cleanup but not
offered for removal: removing them needs root, and systemd deletes them
after two weeks.

Opening an app (Flatseal, Disk Usage Analyzer, VS Code) runs
`uwsm-app -- <app>.desktop` and closes Keepwell.

ClamAV's definition updates download from ClamAV's servers, and package
installs download from your Arch mirrors; both happen only in the terminal,
after you confirm.

## Removing

```bash
omarchy plugin remove keasbeexd.keepwell
```

This removes the plugin directory and its bar entry. It does not remove
Keepwell's state folder, `~/.local/state/keepwell/` (described under
[What it writes](#what-it-writes)): it holds scan logs that name infected
files, the locations of possible secrets, and the last vulnerability result.
Delete that folder yourself if you don't want to keep them.

A scan that is running carries on until it ends, even after removal; stop it
first with **Stop scan**, or with
`systemctl --user stop keepwell-clamscan.service keepwell-gitleaks.service keepwell-osv.service`.

**If deep scans are scheduled, turn the schedule off before removing**
(**Schedule…** at the bottom of the left rail). Otherwise the timer stays and fails harmlessly each time,
since the script it runs is gone. To remove it by hand:

```bash
systemctl --user disable --now keepwell-deep.timer
rm ~/.config/systemd/user/keepwell-deep.timer ~/.config/systemd/user/keepwell-deep.service
systemctl --user daemon-reload
```

**Privacy and SSH settings you turned on stay in effect after removal.** Untick them
in Keepwell first (Network privacy → Change settings, Browser telemetry →
Remove privacy policy) to undo them cleanly. If the plugin is already gone,
these are everything Keepwell can have written:

| File | Undo by hand |
|---|---|
| `/etc/hosts` block from `# BEGIN keepwell…` to `# END keepwell` | delete those lines with `sudoedit /etc/hosts` |
| `/etc/systemd/resolved.conf.d/90-keepwell-no-fallback.conf` | `sudo rm` it, then `sudo systemctl restart systemd-resolved` |
| `/etc/NetworkManager/conf.d/90-keepwell-connectivity.conf`, `90-keepwell-identity.conf` | `sudo rm` them, then `sudo systemctl reload NetworkManager` |
| `/etc/avahi/avahi-daemon.conf`: each `# keepwell:` line and the line after it; a `#keepwell-was: ` prefix | `sudoedit` the file: delete those pairs, strip the prefix, then `sudo systemctl try-restart avahi-daemon` |
| `/etc/chromium/policies/managed/keepwell-privacy.json` | `sudo rm` it |
| `/etc/ssh/sshd_config.d/10-keepwell-keys-only.conf` (Allow SSH keys only) | `sudo rm` it, then `sudo systemctl try-reload-or-restart sshd` |
| `~/.config/uwsm/env.d/90-keepwell-debuginfod`, `90-keepwell-do-not-track` | `rm` them; they stop applying at the next login |

Packages Keepwell installed for you (arch-audit, ClamAV, gitleaks,
Flatseal, Disk Usage Analyzer, UFW) are ordinary packages and stay installed;
ClamAV's `clamav-freshclam` service stays enabled if you turned it on. Items
moved to the Trash stay there until you empty it.

## Credits

The list of telemetry hosts, the set of Chromium privacy policies and the
network privacy settings are adapted from
[omarchy-black-ops](https://github.com/brightwalker25/omarchy-black-ops) by
brightwalker25 (MIT; its notice is in
[licenses/omarchy-black-ops.txt](licenses/omarchy-black-ops.txt)). Where Black
Ops has applied a setting, Keepwell shows it as "managed by Black Ops" and
never changes it.

## Licence

AGPL-3.0-or-later, Copyright (c) 2026 Marc @keasbeexd; see [LICENSE](LICENSE).
Versions up to 1.4.0 were released under MIT.
