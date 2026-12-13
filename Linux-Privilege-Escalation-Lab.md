## Overview

This lab has seven privilege escalation findings, numbered **V1–V7**. Each finding has its own section below with a heading in the format **V# – Vulnerability**, and the screenshot for each finding carries the same number (Screenshot V2 belongs to V2, Screenshot V3 to V3, and so on). Enumeration screenshots are labeled **E1–E5**.

I worked on two lab boxes, `ws-01` and `ws-09`, as the `bthomas` user on both. That is why the shell prompts change between screenshots. The table lists which box each finding was done on.

| Finding | Vulnerability | Host | Evidence |
|---------|---------------|------|----------|
| V1 | World-writable root cron script (`/opt/lab/bin/backup.sh`) | – | Screenshot E4 (discovery only, see V1) |
| V2 | Sudo `find` wildcard allows `-exec` | ws-01 | Screenshot V2 |
| V3 | World-writable root cron script (`/opt/lab/scripts/rotate.sh`) | ws-01 | Screenshot V3 |
| V4 | Root cron job calls a missing executable in a writable directory (`/opt/lab/bin/agent`) | ws-01 | Screenshot V4 |
| V5 | Writable directory at the front of PATH (`/opt/lab/bin`) | ws-01 | Screenshots E4 and V3 |
| V6 | World-writable MOTD script directory (`/etc/update-motd.d/`) | ws-09 | Screenshot V6 |
| V7 | SUID root Python interpreter (`/opt/lab/bin/python3`) | ws-09 | Screenshot V7 |

The SUID Python attack is used only once, in **V7**. V1–V6 each use their own weakness (cron, sudo, PATH or MOTD) to create the SUID shell `/tmp/rootshell` or to open a root shell directly.

---

## Enumeration

<img width="613" height="455" alt="image" src="https://github.com/user-attachments/assets/276fe7aa-0f00-4c38-b31b-fd1fc266435b" />

### Screenshot E1: Initial Access and Sudo Permissions

**What I did:** I logged in to `ws-01` over SSH as `bthomas` and ran `id; sudo -l` to check my user's privileges and which commands I could run with elevated permissions.

**What the screenshots show:** The command is at the bottom of Screenshot E1 and its output is at the top of Screenshot E3. The `id` command confirmed that `bthomas` has UID 1004 and belongs to the `lab` group (GID 1011). The `sudo -l` output showed two commands that can be run without a password:

- `(ALL) NOPASSWD: /usr/bin/find /opt/lab/tools/*`
- `(ALL) NOPASSWD: /opt/lab/tools/probe.sh`

The wildcard in the `find` rule allows extra arguments to be passed to `find`, which leads to **V2**.

<img width="706" height="440" alt="image" src="https://github.com/user-attachments/assets/42474232-dcba-4329-8e01-bb31839f95df" />

### Screenshot E2: Automated Enumeration with LinPEAS

**What I did:** I downloaded and ran LinPEAS from the PEASS-ng GitHub repository using `curl -sL .../linpeas.sh | sh` to scan the system for possible privilege escalation vulnerabilities.

**What the screenshot shows:** LinPEAS running on `ws-01` under the `bthomas` account. I used it to find possible weaknesses, then used the manual commands below to check and confirm the findings.

<img width="579" height="337" alt="image" src="https://github.com/user-attachments/assets/f8713618-e317-4e55-9047-006de42580f4" />

<img width="356" height="321" alt="image" src="https://github.com/user-attachments/assets/d341775b-7f68-44df-96a8-3228463d03c4" />

<img width="608" height="413" alt="image" src="https://github.com/user-attachments/assets/77278837-403a-4f37-b468-fec438c823b8" />

### Screenshots E3–E5: Manual Enumeration

**What I did:** I manually checked several common privilege escalation paths.

| Command | Purpose |
|---------|---------|
| `find / -perm -4000 -type f 2>/dev/null` | Identify files with SUID permissions |
| `ls -la /etc/cron.d/ /etc/crontab` | Inspect scheduled system tasks |
| `grep -R "" /etc/cron.d/` | Review configured cron jobs |
| `find /opt /usr/local /etc -writable -type f 2>/dev/null` | Locate files that my current user can modify |
| `cat /etc/profile.d/*.sh` | Examine login scripts and PATH configuration |

**What the screenshots show:**

- **Screenshot E3 – Sudo rules and SUID binaries:** Along with the `sudo -l` output, the SUID scan found the standard SUID binaries plus `/opt/lab/bin/python3`, which has SUID root permissions (**V7**). `/tmp/rootshell` also appears in the list because I took these enumeration screenshots after I had already worked on some of the findings.

- **Screenshot E4 – Cron jobs and writable files:** I found three custom cron jobs that run as root every five minutes:
  - `lab-backup` runs `/opt/lab/bin/backup.sh` (**V1**)
  - `lab-rotate` runs `/opt/lab/scripts/rotate.sh` (**V3**)
  - `lab-agent` runs `/opt/lab/bin/agent` (**V4**)

  The writable-files search shows that `bthomas` can modify `/opt/lab/bin/backup.sh` and `/opt/lab/scripts/rotate.sh`, which root runs through cron (**V1** and **V3**). The list also includes `/opt/lab/bin/ls` and `/opt/lab/bin/agent`, which are payload files I created for **V5** and **V4**. The `cp: cannot create regular file '/tmp/rootshell'` lines near the top come from that fake `ls` (see **V5**).

- **Screenshot E5 – Login environment:** I reviewed the scripts in `/etc/profile.d/` to see how the system sets environment variables and the PATH (**V5**).

---

## V1 – Privilege Escalation Through a Writable Cron Script (backup.sh)

**What I did:** I found that `/opt/lab/bin` was world-writable (`0777`) and that the root cron job `/etc/cron.d/lab-backup` ran `/opt/lab/bin/backup.sh` every five minutes. I modified the script to copy `/bin/bash` to `/tmp/rootshell` and set the SUID bit on it, and added a second payload that saves the output of `id` to `/tmp/pwned_1`. After the cron job ran, I used `/tmp/rootshell -p` to get elevated access.

**Evidence:** Screenshot E4 shows the `lab-backup` cron job and that `bthomas` can write to `/opt/lab/bin/backup.sh`. The screenshot I originally put in this section was a duplicate of the V7 screenshot (the SUID Python command) and did not show this attack, so I removed it.

**V1 Finding:** A world-writable directory containing scripts executed by root creates a privilege escalation vulnerability. An unprivileged user can modify these scripts and have their commands executed with root permissions when the scheduled task runs.

---

## V2 – Privilege Escalation Through Sudo `find` Permissions

<img width="319" height="45" alt="image" src="https://github.com/user-attachments/assets/621227f6-651f-40df-9e1d-4afa6cb5d297" />

**What I did:** I discovered that `bthomas` could run `/usr/bin/find /opt/lab/tools/*` as root without entering a password (`NOPASSWD`). The wildcard in the sudo rule allowed extra arguments to be passed to `find`, so I used the `-exec` option to launch a Bash shell with root privileges.

```bash
sudo find /opt/lab/tools/ -exec /bin/bash -p \;
```

**Screenshot V2 shows:** Starting from the `bthomas@ws-01` prompt, I ran the `sudo find` command. The system displayed a warning that `/etc/sudoers.d/lab-extra` was world-writable. Despite this warning, the command opened a root shell. Running `id` confirmed full root privileges with `uid=0(root)`, `gid=0(root)`, and `groups=0(root)`.

**V2 Finding:** The sudo configuration allowed an unprivileged user to abuse the `find` command to run a root shell. The world-writable sudoers file is a separate security concern, because unauthorized users may be able to modify sudo permissions.

---

## V3 – Privilege Escalation Through a Writable Cron Script (rotate.sh)

<img width="332" height="92" alt="image" src="https://github.com/user-attachments/assets/903d8957-e73c-420f-8922-431250d498ad" />

**What I did:** I discovered that `/opt/lab/scripts/rotate.sh` was world-writable and run as root by the cron job `/etc/cron.d/lab-rotate`. I modified the script to copy `/bin/bash` to `/tmp/rootshell` and set the SUID bit on it. After the cron job ran, I ran the SUID Bash copy to get elevated privileges.

```bash
/tmp/rootshell -p
```

**Screenshot V3 shows:** Running `/tmp/rootshell -p` opened a privileged shell. Running `id` confirmed that the effective user ID was `euid=0(root)`, while the real user ID stayed `uid=1004(bthomas)`. I also verified that `/tmp/pwned_3` was owned by root and displayed the modified contents of `rotate.sh` using `cat`. The `cp: cannot create regular file '/tmp/rootshell': Permission denied` line appears because typing `ls` ran my fake `ls` from **V5**, which tries to recreate `/tmp/rootshell` as `bthomas` and fails because the root-owned copy already exists. The existing SUID shell kept working.

**V3 Finding:** A world-writable script run by a root cron job allowed an unprivileged user to change commands that later ran with elevated permissions. This allowed the creation of a SUID Bash executable, which gives root privileges.

---

## V4 – Privilege Escalation Through a Writable Cron Directory (agent)

<img width="416" height="77" alt="image" src="https://github.com/user-attachments/assets/9b0aadd6-6d0d-412e-a582-219c94794c47" />

**What I did:** I discovered that `/etc/cron.d/lab-agent` was configured to run `/opt/lab/bin/agent` as root, but the executable did not exist and the directory was writable. I created the missing `agent` script with a payload that copies `/bin/bash` to `/tmp/rootshell` and sets the SUID bit on it. I then made the script executable and waited for the cron job to run.

**Screenshot V4 shows:** Running `/tmp/rootshell -p` opened a privileged shell. The `id` command confirmed that the effective user ID was `euid=0(root)`, while the real user stayed `uid=1004(bthomas)`. I also used `cat` to show the contents of `/opt/lab/bin/agent`, confirming that the script contained this payload:

```bash
#!/bin/bash
cp /bin/bash /tmp/rootshell && chmod u+s /tmp/rootshell
```

**V4 Finding:** A root cron job referencing a missing executable in a writable directory created a privilege escalation vulnerability. An unprivileged user could create the expected executable and have their commands run with root permissions when the scheduled task runs.

---

## V5 – Privilege Escalation Through PATH Hijacking

**What I did:** I found that `/etc/profile.d/lab-path.sh` adds `/opt/lab/bin` to the beginning of the system PATH, and that this directory was writable. I created a fake `ls` in `/opt/lab/bin` that copies `/bin/bash` to `/tmp/rootshell` and sets the SUID bit on it, then runs the real `/usr/bin/ls` so the output looks normal.

**Evidence:** The hijack shows up every time I typed `ls`:

- **Screenshot E4:** Running `ls -la /etc/cron.d/ /etc/crontab` prints `cp: cannot create regular file '/tmp/rootshell': Permission denied` before the normal `ls` output. That `cp` error comes from my fake `ls`, which proves the shell runs `/opt/lab/bin/ls` instead of `/usr/bin/ls`. The same screenshot lists `/opt/lab/bin/ls` among the files `bthomas` can write.
- **Screenshot V3:** Running `ls -la /tmp/pwned_3` prints the same `cp` error.

The `cp` fails in these screenshots because I ran `ls` as `bthomas` and the root-owned `/tmp/rootshell` already existed. When a root process runs `ls` with this PATH, the same payload runs as root and creates the SUID shell.

**V5 Finding:** Placing a writable directory at the beginning of PATH creates a command hijacking vulnerability. An attacker can create a malicious executable with the same name as a legitimate system command. If a privileged process runs that command through the affected PATH, the attacker's code runs with elevated permissions.

---

## V6 – Privilege Escalation Through Writable MOTD Scripts

<img width="598" height="264" alt="image" src="https://github.com/user-attachments/assets/6ee0385f-2394-4f5c-bde0-760b0ceed5a9" />

**What I did:** I discovered that `/etc/update-motd.d/` was world-writable. Scripts in this directory run as root each time a user logs in over SSH. I created a script named `99-lab-pwn` with a payload that copies `/bin/bash` to `/tmp/rootshell` and sets the SUID bit on it, then logged in over SSH as `bthomas` to trigger it.

```bash
#!/bin/bash
cp /bin/bash /tmp/rootshell && chmod u+s /tmp/rootshell
```

**Screenshot V6 shows:** After logging in to `ws-09` as `bthomas`:

- `ls -la /tmp/rootshell` shows that the file is owned by root with the SUID bit set (`-rwsr-xr-x 1 root root ... Oct 14 21:40`), timestamped at the same time as this SSH login.
- `/tmp/rootshell -p` opens a root shell (the prompt changes to `rootshell-5.1#`).
- `cat /etc/update-motd.d/99-lab-pwn` shows the payload above.

**About the `python3` line in this screenshot:** I ran it inside the shell from `/tmp/rootshell -p`, which already had root privileges (effective UID 0). It only switched the shell's real UID and GID to root so `id` would show `uid=0(root) gid=0(root)`. It is not the V7 SUID Python attack. The privilege escalation in V6 comes from the MOTD payload.

**V6 Finding:** A world-writable MOTD script directory creates a privilege escalation vulnerability. Because the login process runs these scripts as root, an unprivileged user can get commands executed with root permissions just by logging in.

---

## V7 – Privilege Escalation Through a SUID Python Binary

<img width="531" height="51" alt="image" src="https://github.com/user-attachments/assets/03266c7f-5a00-4c4b-b619-1baf854d6389" />

**What I did:** I identified that `/opt/lab/bin/python3` was owned by root and had the SUID bit set. I used it to run a Python command that sets the user ID to root and launches a Bash shell.

```bash
/opt/lab/bin/python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

**Screenshot V7 shows:** Starting from the `bthomas@ws-09` prompt, I ran the Python command and got a root shell. Running `id` confirmed that the user ID changed to `uid=0(root)`, while the group ID stayed `gid=1004(bthomas)` with membership in the `lab` group.

**V7 Finding:** A root-owned Python interpreter with the SUID bit set is a serious privilege escalation vulnerability. Because Python can run operating system commands, an unprivileged user can abuse the SUID executable to change their user ID and launch a shell with root privileges.