# Online Admission System - Web Application Vulnerability Assessment

Black-box assessment of the Centurion University **Online Admission System** at `http://192.168.77.90/`. Four distinct vulnerability classes were found and exploited end to end: **SQL injection** (admin authentication bypass → full database dump), **plaintext password storage**, **information disclosure** (a leftover deployment file in the web root), and **OS command injection** (unauthenticated remote code execution). Each finding is documented from an attacker's perspective - how it was discovered, the exact request or payload, the server's response, the resulting effect - and mapped to OWASP/CWE with a root cause and fix.

> **Attribution:** The target is based on the free *Online Admission System* PHP project from [projectworlds](https://projectworlds.com/free-projects/php-projects/), modified by the instructor to be insecure for this lab.

## Lab Environment

| Item | Value |
|------|-------|
| Target | Online Admission System `http://192.168.77.90/` (isolated classroom LAN) |
| Scope | **`192.168.77.90` ONLY** - no scanning or attacking anything else |
| Stack | Apache 2.4.67 (Debian), PHP, MySQL/MariaDB, `PHPSESSID` session cookie |
| Database | schema `oas` on `localhost`, MySQL `root` with **no password** (from `install-notes.txt`) |
| Admin accounts (recovered) | `AD00000001 / admin`, `AD00002 / QCoxFrwx` - stored in plaintext |
| Attacker box | Kali (`champuser`) - Firefox, Burp Suite Community, sqlmap |

## Findings Summary

| # | Finding | Vulnerability class | Location | OWASP (2021) | CWE |
|---|---------|---------------------|----------|--------------|-----|
| 1 | Admin authentication bypass → full DB dump | SQL injection | `/adminlogin.php` (`a_id`) | A03 Injection | CWE-89 |
| 2 | Passwords stored in cleartext | Cryptographic failure | `oas.t_admin` / `t_user` | A02 Cryptographic Failures | CWE-256 |
| 3 | Leftover deployment file + `robots.txt` leak | Security misconfiguration | `/install-notes.txt`, `/robots.txt` | A05 Security Misconfiguration | CWE-538 / CWE-200 |
| 4 | Unauthenticated command injection (RCE) | OS command injection | `/tools.php` | A03 Injection | CWE-78 |

* * *

## Finding 1 - SQL Injection: Admin Authentication Bypass + Database Dump

**Where:** `/adminlogin.php` (POST, `a_id`) | **Tools:** Burp Suite, sqlmap | **OWASP:** A03 Injection | **CWE:** CWE-89 (SQL Injection) | **ATT&CK:** T1190, T1078 (Valid Accounts)

**Vulnerable input:** the **Admin ID** field (`a_id`) on the admin login form. It is concatenated directly into a SQL query.

### How it was discovered

1. Viewing the admin login page source showed the form fields: `a_id` (Admin ID), `a_ps` (password), `a_sub` (submit).

**Admin login form - `a_id` / `a_ps` / `a_sub` fields:**
<img width="780" src="https://github.com/user-attachments/assets/97ac09ac-22b9-4b9b-b928-785ae45dfe80" />

2. I sent the login through Burp Repeater and compared an **always-true** condition against an **always-false** one. The only difference between the two requests is `'1'='1'` vs `'1'='2'`, and that alone decided whether the server logged me in - proof the input runs inside the SQL query.

### Payload / request

Submitted in the Admin ID field (the password is irrelevant):

```
Admin ID: test' OR '1'='1'#
Password: test
```

The request body Burp sent:

```
POST /adminlogin.php HTTP/1.1
Host: 192.168.77.90
Content-Type: application/x-www-form-urlencoded

a_id=test' OR '1'='1'#&a_ps=test&a_sub=Login&txtid=
```

**True condition `' OR '1'='1'#` → `302 Found`, `location: admin.php` (logged in):**
<img width="780" src="https://github.com/user-attachments/assets/b843cc87-f7f2-4328-ab4c-a91ebd73c568" />

**Control `' OR '1'='2'#` → `200 OK`, "Invalid Login" (rejected):**
<img width="780" src="https://github.com/user-attachments/assets/b4770ac4-748a-4f30-8bce-f1569b49e4f5" />

### Result

The true payload dropped me into the staff **Administration Cell** as `admin`, with no password - showing every applicant's record (name, DOB, email, contact number).

**Admin dashboard after the bypass (no password used):**
<img width="780" src="https://github.com/user-attachments/assets/569d91b8-bb7a-4699-b4f4-b96d250b1372" />

### Data extraction (same flaw, automated)

Because `a_id` is injectable, sqlmap turns the bypass into a full database dump. I saved the login request to `login.req` and pointed sqlmap at the `a_id` parameter:

```bash
sqlmap -r login.req -p a_id --batch --dbms=mysql --not-string="Invalid Login" --dbs
sqlmap -r login.req -p a_id --batch --dbms=mysql --not-string="Invalid Login" -D oas --tables
sqlmap -r login.req -p a_id --batch --dbms=mysql --not-string="Invalid Login" -D oas -T t_admin --dump
sqlmap -r login.req -p a_id --batch --dbms=mysql --not-string="Invalid Login" -D oas -T t_user  --dump
```

**sqlmap pointed at the `a_id` parameter:**
<img width="780" src="https://github.com/user-attachments/assets/948121f5-f044-4a0d-8f2d-6667f1d61963" />

sqlmap confirmed MySQL (MariaDB fork) on Apache 2.4.67 and enumerated the `oas` schema (`t_admin`, `t_user`, `t_user_data`, `t_userdoc`, `t_usermark`, `t_status`), then dumped the tables.

**`t_admin` dump - admin accounts and passwords:**
<img width="780" src="https://github.com/user-attachments/assets/8adea4be-13d0-4485-b857-14df90edb6c3" />

**`t_user` dump - every applicant's personal data:**
<img width="780" src="https://github.com/user-attachments/assets/e8977685-75fb-4e6f-8d3a-414278ddce04" />

<img width="780" src="https://github.com/user-attachments/assets/7f5de1cd-4316-481a-8fb4-abf5e65551f8" />

### Why it works (root cause)

The login handler builds its query by pasting the form input straight into the SQL string, roughly `SELECT * FROM t_admin WHERE ad_id = '<input>' ...`. The `'` closes the ID string early, `OR '1'='1'` makes the condition always true, and `#` comments out the rest of the query, so the first admin row is returned and treated as a valid login.

### Security impact

Complete authentication bypass of the most privileged role, plus a full database read: every applicant's personal data and every admin credential, with no password needed. The same flaw appears across the app's pages, so it is systemic.

### Fix

Use prepared statements with bound parameters everywhere input reaches SQL (`DB::select('... WHERE ad_id = ?', [$a_id])`), verify passwords with `password_verify()` instead of comparing them in the query, return a generic login-failure message, and use a least-privilege database account.

* * *

## Finding 2 - Plaintext Password Storage

**Where:** `oas.t_admin` (and `t_user`), the `ad_pswd` column | **OWASP:** A02 Cryptographic Failures | **CWE:** CWE-256 (Plaintext Storage of a Password)

**How it was discovered:** the `t_admin` dump from Finding 1 returned the password column as readable text, not as a hash.

**`t_admin` - passwords stored in cleartext (`admin`, `QCoxFrwx`):**
<img width="780" src="https://github.com/user-attachments/assets/8adea4be-13d0-4485-b857-14df90edb6c3" />

The `ad_pswd` values come back as `admin` and `QCoxFrwx` - plain, human-readable strings. A 32-hex-character MD5 or a `$2y$` bcrypt string would indicate hashing; these are neither.

### Why it works (root cause)

Passwords are written to the database as-is, with no hashing or salting. Anyone who can read the table (via the SQL injection in Finding 1, or the `root`/no-password database from Finding 3) immediately has every usable password.

### Security impact

Every recovered password is instantly usable - no cracking required. Because people reuse passwords, these also put the account holders at risk on other systems. This is a separate root cause from the injection: even if the injection were fixed, the passwords would still be stored unsafely.

### Fix

Hash passwords with a slow, salted algorithm (bcrypt or argon2id), enforce a password policy, and require staff to reset credentials after this exposure.

* * *

## Finding 3 - Information Disclosure: `robots.txt` + Leftover `install-notes.txt`

**Where:** `/robots.txt`, `/install-notes.txt` | **Tools:** browser | **OWASP:** A05 Security Misconfiguration | **CWE:** CWE-538 (Files Accessible to External Parties), CWE-200 (Exposure of Sensitive Information)

### How it was discovered

1. `robots.txt` is a standard recon step. It only *asks* crawlers to stay away - it blocks no one - so listing sensitive paths there points an attacker straight at them.

```
http://192.168.77.90/robots.txt
```

**`robots.txt` - advertises the hidden paths:**
<img width="620" src="https://github.com/user-attachments/assets/79542a59-61c0-4815-b766-bc267f501f1f" />

It disallows `/install-notes.txt`, `/studentdoc/`, `/studentpic/`, and `/studentproof/`.

2. I browsed to the first path. The server returned the deployment notes with no login required.

```
http://192.168.77.90/install-notes.txt
```

**`install-notes.txt` - deployment notes left in the web root:**
<img width="780" src="https://github.com/user-attachments/assets/6bce933a-6725-4d68-8fe9-b83db5534643" />

### What the file exposes

- **Staff console:** `/adminlogin.php`
- **Admin credentials:** `AD00000001 / admin` and `AD00002 / QCoxFrwx`
- **Database:** MySQL on localhost, user `root` with **no password**, schema `oas`
- **Upload folders in the web root** with directory listing deliberately left on
- **Network tool:** `/tools.php` (the ping page exploited in Finding 4)

The file is even headed *"left by the install contractor -- do not publish!"* with a TODO list of fixes that were never applied.

### Why it works (root cause)

A sensitive deployment file was left inside the web root, and `robots.txt` advertises its exact location. Neither is access-controlled.

### Security impact

An unauthenticated attacker gets admin credentials, full database access details, and a map of every hidden page and folder - the starting point for all the other findings.

### Fix

Remove the file from the web root, rotate every credential it lists, set a password on the MySQL `root` account, and protect sensitive paths with access controls instead of naming them in `robots.txt`.

* * *

## Finding 4 - OS Command Injection: `/tools.php` (Unauthenticated RCE)

**Where:** "Connectivity Diagnostics" page at `/tools.php` | **OWASP:** A03 Injection | **CWE:** CWE-78 (OS Command Injection) | **ATT&CK:** T1190, T1059 (Command and Scripting Interpreter)

**Vulnerable input:** the host/IP field on the diagnostic page, which is passed to a system `ping` command. The page requires **no login**.

### How it was discovered

1. `/tools.php` was named in `install-notes.txt` (Finding 3) as a "ping test for the campus network team".
2. A ping tool typically passes the user's input to a shell command, so I tested whether I could append my own command with `;`.

### Payload / request

Entered in the host field:

```
127.0.0.1; id
```

The page ran the ping **and then my command**, returning the web-server user:

**`127.0.0.1; id` → `uid=33(www-data) gid=33(www-data)`:**
<img width="700" src="https://github.com/user-attachments/assets/43df70d7-1b01-4c08-b110-647636d022b2" />

This is remote code execution. I confirmed it further:

**`127.0.0.1; uname -a` → OS and kernel:**
<img width="780" src="https://github.com/user-attachments/assets/79309282-d6bf-40ec-9bd6-d861dd377851" />

**`127.0.0.1; cat /etc/passwd` → arbitrary file read:**
<img width="780" src="https://github.com/user-attachments/assets/7cf74762-7a5c-41ae-af1a-28f07e1c5b10" />

### Why it works (root cause)

The page builds a shell command by pasting the input into it (e.g. `ping -c 2 <input>`) with no validation, and there is no login check on the page. The `;` ends the ping and starts the attacker's command, which runs as the web-server user.

### Security impact

The most severe finding: anyone on the network, with no account, runs arbitrary commands as `www-data`. This gives full control of the application on its own - from here an attacker can read any file, dump the database directly (`root` with no password, from Finding 3), or open a reverse shell.

### Fix

Never pass user input to a shell - validate the input to an IP-address/hostname allowlist and call `ping` with an argument array instead of a shell string. Require an admin session on `/tools.php` itself; note that a login check alone is insufficient, because the admin credentials are already leaked and the field is injectable regardless. Input validation is the fix that matters.

* * *

## Attack Chain Summary

1. **Finding 3** (`install-notes.txt`) hands over admin credentials, the `root`/no-password database, and the location of `/tools.php`.
2. **Finding 1** (SQL injection) bypasses the admin login and dumps the entire `oas` database.
3. **Finding 2** (plaintext storage) means every dumped password is immediately usable.
4. **Finding 4** (command injection) gives unauthenticated code execution on the server itself - the highest-impact outcome, reachable with none of the others.

## Sources

- **Base application:** projectworlds *Online Admission System* (PHP/MySQL), modified by the instructor for this lab
- **OWASP Top 10 (2021):** A02 Cryptographic Failures, A03 Injection, A05 Security Misconfiguration
- **CWE:** CWE-78 (OS Command Injection), CWE-89 (SQL Injection), CWE-200 (Information Exposure), CWE-256 (Plaintext Storage of a Password), CWE-538 (Files Accessible to External Parties)
- **MITRE ATT&CK:** T1190 (Exploit Public-Facing Application), T1078 (Valid Accounts), T1059 (Command and Scripting Interpreter)
- **Tools:** Burp Suite Community, sqlmap, Firefox