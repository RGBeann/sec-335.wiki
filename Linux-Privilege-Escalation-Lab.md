Enumeration:

<img width="613" height="455" alt="image" src="https://github.com/user-attachments/assets/276fe7aa-0f00-4c38-b31b-fd1fc266435b" />

### Screenshot 1: Initial Access and Sudo Permissions

**What I did:** I accessed `ws-01` as `bthomas` and ran `id; sudo -l` to identify my user privileges and check which commands I could execute with elevated permissions.

**What the screenshot shows:** The `id` command confirmed that `bthomas` has UID 1004 and belongs to the `lab` group (GID 1011). The `sudo -l` output revealed two commands that can be executed without a password:

- `(ALL) NOPASSWD: /usr/bin/find /opt/lab/tools/*`
- `(ALL) NOPASSWD: /opt/lab/tools/probe.sh`

The wildcard in the `find` permission may allow additional arguments to be passed, potentially creating a privilege escalation opportunity. This finding leads to **V2**.

<img width="706" height="440" alt="image" src="https://github.com/user-attachments/assets/42474232-dcba-4329-8e01-bb31839f95df" />


### Screenshot 2: Automated Enumeration with LinPEAS

**What I did:** I downloaded and executed LinPEAS from the PEASS-ng GitHub repository using `curl -sL .../linpeas.sh | sh` to automatically scan the system for potential privilege escalation vulnerabilities.

**What the screenshot shows:** LinPEAS running on `ws-01` under the `bthomas` account. The tool was used to identify possible security weaknesses and privilege escalation paths. I then used manual commands to investigate and verify the findings.

<img width="579" height="337" alt="image" src="https://github.com/user-attachments/assets/f8713618-e317-4e55-9047-006de42580f4" />

<img width="356" height="321" alt="image" src="https://github.com/user-attachments/assets/d341775b-7f68-44df-96a8-3228463d03c4" />

<img width="608" height="413" alt="image" src="https://github.com/user-attachments/assets/77278837-403a-4f37-b468-fec438c823b8" />


### Screenshots 3–5: Manual Privilege Escalation Enumeration

**What I did:** I manually investigated several common privilege escalation methods to identify potential vulnerabilities that could allow elevated access.

| Command | Purpose |
|---------|---------|
| `find / -perm -4000 -type f 2>/dev/null` | Identify files with SUID permissions |
| `ls -la /etc/cron.d/ /etc/crontab` | Inspect scheduled system tasks |
| `grep -R "" /etc/cron.d/` | Review configured cron jobs |
| `find /opt /usr/local /etc -writable -type f 2>/dev/null` | Locate files that my current user can modify |
| `cat /etc/profile.d/*.sh` | Examine login scripts and PATH configurations |

**What the screenshots show:**

- **Screenshot 3 – SUID Enumeration:** The scan identified standard SUID binaries along with `/opt/lab/bin/python3`, which has SUID root permissions. This presents a potential privilege escalation path explored in **V7**.

- **Screenshot 4 – Cron Jobs:** I discovered three custom scheduled tasks running as root every five minutes:
  - `lab-backup` executes `/opt/lab/bin/backup.sh` (**V1**).
  - `lab-rotate` executes `/opt/lab/scripts/rotate.sh` (**V3**).
  - `lab-agent` executes `/opt/lab/bin/agent` (**V4**).

- **Screenshot 5 – Writable Files:** The enumeration revealed that `bthomas` has write permissions on `/opt/lab/bin/backup.sh` and `/opt/lab/scripts/rotate.sh`. Since these scripts are executed by root through cron, they represent potential privilege escalation vulnerabilities associated with **V1** and **V3**.

- **Screenshot 5 – Login Environment:** I also examined scripts within `/etc/profile.d/` to understand how the system configures environment variables and the PATH. This investigation relates to **V5**.

