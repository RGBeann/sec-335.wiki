# Living Off the Land Binaries (LOLBins) - Execution and Documentation

## Task 1 - LOLBin Identification and Documentation

The goal of this section is to identify Windows binaries that can be used for legitimate administration but can also be abused by threat actors. The two advisories used for this lab focus on Volt Typhoon and its use of built-in Windows tools to blend malicious activity into normal system administration.

### 1. wmic.exe

**Full Path:** `C:\Windows\System32\wbem\wmic.exe`

**Legitimate Purpose:**  
WMIC is the command-line interface for Windows Management Instrumentation. It is used to query and manage Windows systems.

**Abuse Method:**  
Volt Typhoon used WMIC to collect system information and execute processes. The advisory also documents WMIC being used to launch `ntdsutil.exe` to copy Active Directory data.

**MITRE ATT&CK:**  
`T1047 - Windows Management Instrumentation`

---

### 2. ntdsutil.exe

**Full Path:** `C:\Windows\System32\ntdsutil.exe`

**Legitimate Purpose:**  
Administrative utility used to manage and maintain Active Directory Domain Services.

**Abuse Method:**  
It can be used to create copies of the `NTDS.dit` database and registry hives. These copies can expose domain password hashes.

**MITRE ATT&CK:**  
`T1003.003 - OS Credential Dumping: NTDS`

---

### 3. powershell.exe

**Full Path:** `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`

**Legitimate Purpose:**  
Windows scripting and automation environment used for administration and configuration.

**Abuse Method:**  
Volt Typhoon used PowerShell to query Security Event Log entries such as Event ID 4624 to identify successful logons, users, and authentication activity.

**MITRE ATT&CK:**  
`T1059.001 - Command and Scripting Interpreter: PowerShell`

---

### 4. netsh.exe

**Full Path:** `C:\Windows\System32\netsh.exe`

**Legitimate Purpose:**  
Displays and modifies Windows network, interface, and firewall settings.

**Abuse Method:**  
Volt Typhoon used Netsh PortProxy rules to forward network traffic through compromised systems.

**MITRE ATT&CK:**  
`T1090 - Proxy`

---

### 5. vssadmin.exe

**Full Path:** `C:\Windows\System32\vssadmin.exe`

**Legitimate Purpose:**  
Manages Windows Volume Shadow Copies used for backup and recovery.

**Abuse Method:**  
Volt Typhoon used Volume Shadow Copy functionality so locked files such as `NTDS.dit` could be accessed.

**MITRE ATT&CK:**  
`T1006 - Direct Volume Access`

---

### 6. cmd.exe

**Full Path:** `C:\Windows\System32\cmd.exe`

**Legitimate Purpose:**  
Standard Windows command-line interpreter for running commands, scripts, and utilities.

**Abuse Method:**  
Threat actors can use CMD to execute discovery commands, launch other LOLBins, perform file operations, and redirect command output.

**MITRE ATT&CK:**  
`T1059.003 - Command and Scripting Interpreter: Windows Command Shell`

---

### 7. systeminfo.exe

**Full Path:** `C:\Windows\System32\systeminfo.exe`

**Legitimate Purpose:**  
Displays information about the Windows operating system and hardware configuration.

**Abuse Method:**  
Threat actors can use it to collect OS details and system configuration information during reconnaissance.

**MITRE ATT&CK:**  
`T1082 - System Information Discovery`

---

### 8. tasklist.exe

**Full Path:** `C:\Windows\System32\tasklist.exe`

**Legitimate Purpose:**  
Displays currently running processes and related process information.

**Abuse Method:**  
Volt Typhoon used `tasklist /v` to identify running applications, processes, and other process details.

**MITRE ATT&CK:**  
`T1057 - Process Discovery`

---

### 9. net.exe

**Full Path:** `C:\Windows\System32\net.exe`

**Legitimate Purpose:**  
Windows administrative utility used for users, groups, services, shares, and network resources.

**Abuse Method:**  
Commands such as `net localgroup administrators` and `net group "Domain Admins" /dom` can identify privileged users and groups.

**MITRE ATT&CK:**  
`T1069.001 - Permission Groups Discovery: Local Groups`  
`T1069.002 - Permission Groups Discovery: Domain Groups`

---

### 10. whoami.exe

**Full Path:** `C:\Windows\System32\whoami.exe`

**Legitimate Purpose:**  
Displays the username and security context of the currently logged-on account.

**Abuse Method:**  
Threat actors can use Whoami to identify which account they are operating under and determine available group memberships and privileges.

**MITRE ATT&CK:**  
`T1033 - System Owner/User Discovery`

---

### 11. ipconfig.exe

**Full Path:** `C:\Windows\System32\ipconfig.exe`

**Legitimate Purpose:**  
Displays TCP/IP configuration including IP addresses, gateways, DNS settings, and network interfaces.

**Abuse Method:**  
`ipconfig /all` can be used to gather network configuration information and help map the victim environment.

**MITRE ATT&CK:**  
`T1016 - System Network Configuration Discovery`

---

### 12. ping.exe

**Full Path:** `C:\Windows\System32\ping.exe`

**Legitimate Purpose:**  
Tests network connectivity using ICMP echo requests.

**Abuse Method:**  
It can be used to determine whether remote systems and IP addresses are reachable.

**MITRE ATT&CK:**  
`T1016.001 - Internet Connection Discovery`

---

### 13. certutil.exe

**Full Path:** `C:\Windows\System32\certutil.exe`

**Legitimate Purpose:**  
Microsoft certificate-services utility used to inspect and manage certificates and certificate-related data. It can also encode and decode files.

**Abuse Method:**  
Both assigned Volt Typhoon advisories list Certutil as a living-off-the-land tool. The advisories do not specify the exact Certutil command used. In this lab, Certutil was used to decode previously encoded text using a trusted Windows binary.

**MITRE ATT&CK:**  
`T1140 - Deobfuscate/Decode Files or Information`

---

## Task 1 Questions

### 1. Which LOLBin appears in both advisories?

There is more than one. At least 15 utilities overlap between the advisories:

`certutil`, `dnscmd`, `ldifde`, `makecab`, `net`, `netsh`, `nltest`, `ntdsutil`, `PowerShell`, `reg`, `systeminfo`, `tasklist`, `wevtutil`, `WMIC`, and `xcopy`.

The advisories describe these utilities as legitimate operating-system tools that can be used for discovery, lateral movement, collection, and other post-compromise activity.

### 2. Why do state-sponsored actors prefer LOLBins over custom malware?

LOLBins are already installed and trusted on Windows systems. A threat actor can use them for reconnaissance, credential access, command execution, and other actions without installing a unique malicious program.

This helps malicious activity blend into normal Windows administration and can reduce alerts that would normally be caused by introducing unknown third-party executables.

### 3. What is the "living off the land" naming convention based on?

The term refers to attackers using tools and resources that already exist inside the compromised environment rather than bringing all of their own software.

A LOLBin is a legitimate executable that is repurposed for malicious activity.

---

# Task 2 - Discovery and Reconnaissance

For this section, open Command Prompt on the Windows 10 VM and run each discovery command. Capture a screenshot of the output for each command.

## 1. systeminfo.exe

Run:

```cmd
systeminfo
```

The output on the VM showed:

- Hostname: `DESKTOP-64LA2VE`
- Windows 10 build `17763`
- Microsoft as the system manufacturer
- `WORKGROUP` membership
- Local logon server
- Memory and hardware information

An attacker could use the operating-system version and build information to fingerprint the machine and determine which techniques or vulnerabilities may apply.

**MITRE ATT&CK:**  
`T1082 - System Information Discovery`

<img width="1008" height="544" alt="02-ipconfig" src="https://github.com/user-attachments/assets/6edd4b2b-f5dd-4951-8a91-b38a579bda9b" />

---

## 2. ipconfig.exe

Run:

```cmd
ipconfig /all
```

The VM showed:

- IPv4 address: `10.0.17.62`
- Default gateway: `10.0.17.2`
- DNS server: `10.0.17.2`
- DHCP server: `10.0.17.2`
- Hostname: `DESKTOP-64LA2VE`

An attacker could use this information to identify the local subnet, network infrastructure, DNS configuration, gateway, and possible nearby systems.

**MITRE ATT&CK:**  
`T1016 - System Network Configuration Discovery`

<img width="1008" height="544" alt="02-ipconfig" src="https://github.com/user-attachments/assets/5471544b-0eb7-4965-b514-346c00babd50" />

---

## 3. whoami.exe

Run:

```cmd
whoami /all
```

The output identified the current account as `champuser` and displayed:

- User SID
- Group memberships
- Security privileges
- Current security context

An attacker could use this information to determine whether the current account has elevated rights and what privileges are available.

**MITRE ATT&CK:**  
`T1033 - System Owner/User Discovery`

<img width="1249" height="792" alt="03-whoami-groups" src="https://github.com/user-attachments/assets/8561606c-e533-448e-ad56-9f129332a693" />
<img width="1195" height="628" alt="04-whoami-privileges" src="https://github.com/user-attachments/assets/06d86885-9327-4f77-9b5d-a82b327923d0" />


---

## 4. tasklist.exe

Run:

```cmd
tasklist /v
```

The command displays:

- Running processes
- Process IDs
- Sessions
- Usernames
- Memory usage
- Window titles

The output may be several screens long. A screenshot showing part of the process list is enough to demonstrate that the command worked.

An attacker could use the process list to identify security software, administrative programs, active applications, and other useful processes.

**MITRE ATT&CK:**  
`T1057 - Process Discovery`

<<img width="1243" height="844" alt="05-tasklist" src="https://github.com/user-attachments/assets/61a9b235-df10-494f-a1a6-bf06afd92ac5" />

---

## 5. netstat.exe

Run:

```cmd
netstat -ano
```

The output displays:

- TCP connections
- UDP endpoints
- Local addresses
- Remote addresses
- Connection states
- Process IDs

One connection in the lab was shown in the `ESTABLISHED` state. PID `2496` identified the process associated with that connection.

An attacker could use this information to identify listening services, active communications, and processes that may be useful for additional reconnaissance or lateral movement.

**MITRE ATT&CK:**  
`T1016 - System Network Configuration Discovery`

<img width="1075" height="841" alt="06-netstat" src="https://github.com/user-attachments/assets/92af134e-d06e-4d36-8c74-38e0df2de77b" />
---

## 6. net.exe

Run:

```cmd
net localgroup administrators
```

The lab VM showed two members of the local Administrators group:

- `Administrator`
- `champuser`

The output also states that members of the Administrators group have complete and unrestricted access to the computer or domain.

An attacker could use this command to identify privileged accounts.

**MITRE ATT&CK:**  
`T1069.001 - Permission Groups Discovery: Local Groups`

<img width="967" height="214" alt="07-net-admins" src="https://github.com/user-attachments/assets/41c1ea83-41f5-44ac-bc8a-2de01e67bd17" />
---

## 7. wmic.exe

Run:

```cmd
wmic path win32_logicaldisk get caption,filesystem,freespace,size,volumename
```

The lab VM showed a single `C:` NTFS volume along with its available free space and total size.

An attacker could use this information to determine how much storage is available for collected data, temporary files, archives, or tools.

**MITRE ATT&CK:**  
`T1082 - System Information Discovery`

<img width="645" height="85" alt="08-wmic-logicaldisk" src="https://github.com/user-attachments/assets/b2593267-e33b-4da8-8bd1-e66d4ff89f26" />
---

## 8. PowerShell.exe

Run:

```cmd
powershell.exe -Command "Get-EventLog Security -InstanceId 4624 -Newest 10"
```

The command returned recent successful logon events.

Event ID `4624` represents a successful Windows logon. These events can expose usernames and authentication activity.

An attacker could use this information to identify users who have recently accessed the system and understand authentication patterns.

**MITRE ATT&CK:**  
`T1033 - System Owner/User Discovery`

**Execution Method:**  
`T1059.001 - PowerShell`

<img width="1141" height="267" alt="09-powershell-logons" src="https://github.com/user-attachments/assets/eb9820a4-41d5-408b-b61f-06c1209306fb" />
---

# Task 3 - Execution, Download, and Defense Evasion

Create a temporary working directory:

```cmd
mkdir C:\temp
```

The demonstrations below use harmless files and localhost-only configuration.

---

## 1. certutil.exe

Create a harmless text file and encode it:

```cmd
echo Harmless Certutil LOLBin demonstration > C:\temp\certutil-original.txt
certutil.exe -encode C:\temp\certutil-original.txt C:\temp\certutil-encoded.txt
```

Delete the original:

```cmd
del C:\temp\certutil-original.txt
```

Decode the encoded file:

```cmd
certutil.exe -decode C:\temp\certutil-encoded.txt C:\temp\certutil-decoded.txt
```

Verify the contents:

```cmd
type C:\temp\certutil-decoded.txt
```

Certutil is a legitimate Microsoft certificate utility, but its ability to encode and decode files can also be abused.

Using a trusted Windows binary allows encoded information to be decoded without installing a separate decoding program.

**MITRE ATT&CK:**  
`T1140 - Deobfuscate/Decode Files or Information`

<img width="1096" height="168" alt="10-certutil-decode" src="https://github.com/user-attachments/assets/dd6a8770-fc8a-4708-8050-2e0e2b9d0cfa" />
Clean up:

```cmd
del C:\temp\certutil-encoded.txt
del C:\temp\certutil-decoded.txt
```

---

## 2. PowerShell.exe

Run:

```cmd
powershell.exe -Command "Invoke-WebRequest -Uri 'https://www.example.com/' -OutFile 'C:\temp\powershell-demo.html'"
```

Verify that the file was created:

```cmd
dir C:\temp\powershell-demo.html
```

PowerShell can retrieve files over HTTP without requiring a separate download program.

Because PowerShell is built into Windows and commonly used for legitimate administration, malicious commands may blend into normal activity.

**MITRE ATT&CK:**  
`T1059.001 - Command and Scripting Interpreter: PowerShell`

**Related Transfer Behavior:**  
`T1105 - Ingress Tool Transfer`

<img width="1300" height="280" alt="11-powershell-download" src="https://github.com/user-attachments/assets/7b447703-a7b6-493d-b6b6-0e8b6433e08e" />
Clean up:

```cmd
del C:\temp\powershell-demo.html
```

---

## 3. wmic.exe

Run:

```cmd
wmic process call create "cmd.exe /c echo Harmless WMIC LOLBin demonstration > C:\temp\wmic-demo.txt"
```

Verify that the command executed:

```cmd
type C:\temp\wmic-demo.txt
```

WMIC created a new `cmd.exe` process which wrote the harmless text file.

A threat actor can use WMI to execute commands using built-in Windows management infrastructure instead of introducing a separate execution utility.

The Volt Typhoon advisory documents WMIC process creation being used to launch `ntdsutil.exe`.

**MITRE ATT&CK:**  
`T1047 - Windows Management Instrumentation`

<img width="1279" height="318" alt="12-wmic-process-create" src="https://github.com/user-attachments/assets/1237d077-077c-4932-912d-1f12210b8ec4" />
Clean up:

```cmd
del C:\temp\wmic-demo.txt
```

---

## 4. cmd.exe

Run:

```cmd
cmd.exe /c "echo Harmless CMD LOLBin demonstration > C:\temp\cmd-demo.txt"
```

Verify the output:

```cmd
type C:\temp\cmd-demo.txt
```

CMD is the built-in Windows command interpreter.

Because it is normally present on Windows systems and is frequently used by legitimate software and administrators, simply seeing `cmd.exe` execute does not automatically indicate malicious activity.

**MITRE ATT&CK:**  
`T1059.003 - Command and Scripting Interpreter: Windows Command Shell`

<img width="1090" height="147" alt="13-cmd-execution" src="https://github.com/user-attachments/assets/18269333-40c7-408c-8b3a-5c2ac160b15e" />
Clean up:

```cmd
del C:\temp\cmd-demo.txt
```

---

## 5. vssadmin.exe

Run the following command to inspect existing shadow copies without changing the system:

```cmd
vssadmin list shadows
```

Vssadmin manages the Windows Volume Shadow Copy Service.

Volt Typhoon abused shadow-copy functionality to access copies of files such as `NTDS.dit`, which is normally locked while Active Directory is running.

The advisory shows the actor using:

```cmd
vssadmin create shadow /for=C:
```

The lab demonstration should remain limited to viewing existing shadow-copy information.

**MITRE ATT&CK:**  
`T1006 - Direct Volume Access`

<img width="1081" height="333" alt="14-vssadmin-original-evidence" src="https://github.com/user-attachments/assets/c7c395e5-096c-4861-a011-8a9a77f457ba" />
---

## 6. netsh.exe

Open Command Prompt as Administrator.

Create a localhost-only PortProxy rule:

```cmd
netsh interface portproxy add v4tov4 listenaddress=127.0.0.1 listenport=9999 connectaddress=127.0.0.1 connectport=80
```

Verify the rule:

```cmd
netsh interface portproxy show v4tov4
```

The rule maps:

`127.0.0.1:9999`

to:

`127.0.0.1:80`

Both addresses are localhost, so the demonstration remains inside the VM.

Volt Typhoon abused Netsh PortProxy functionality to redirect traffic through compromised systems. Because the forwarding is handled through a trusted Windows networking utility, it can blend into legitimate administration.

**MITRE ATT&CK:**  
`T1090 - Proxy`

**Related Technique:**  
`T1112 - Modify Registry`

<img width="1183" height="319" alt="15-netsh-portproxy" src="https://github.com/user-attachments/assets/169260ae-70c3-4e61-acfa-e997899c10af" />
Remove the rule:

```cmd
netsh interface portproxy delete v4tov4 listenaddress=127.0.0.1 listenport=9999
```

Verify that it is gone:

```cmd
netsh interface portproxy show v4tov4
```

---

# Task 3 Questions

## 1. Which LOLBin can download files without triggering typical firewall alerts?

`bitsadmin.exe` can use the legitimate Windows Background Intelligent Transfer Service to perform background downloads.

BITS is normally used for legitimate Windows downloads and updates, so its network traffic can blend into expected activity and may be less obvious to simple firewall rules.

---

## 2. How can regsvr32.exe execute code without writing files to disk?

`regsvr32.exe` can be abused to retrieve and execute remotely hosted scriptlet content using legitimate Windows components.

The script can be processed without first being saved as a normal executable file, reducing file-based artifacts.

Regsvr32 is not discussed in the two Volt Typhoon advisories used for the lab. This question covers broader LOLBin behavior.

---

## 3. Why is msbuild.exe dangerous in environments with .NET installed?

`msbuild.exe` is a legitimate Microsoft build utility that can process project files containing executable build logic, including inline .NET code.

This allows code to execute through a trusted Microsoft-signed program instead of an unfamiliar executable.

MSBuild is not discussed in the two Volt Typhoon advisories used for this lab.

---

# Task 4 - LOLBin Detection and Threat Report

## Part A - Install and Configure Sysmon

Create a directory for Sysmon:

```cmd
mkdir C:\Sysmon
```

Place `Sysmon64.exe` inside:

```text
C:\Sysmon
```

Download the SwiftOnSecurity Sysmon configuration:

```cmd
powershell.exe -Command "Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml' -OutFile 'C:\Sysmon\sysmonconfig-export.xml'"
```

Verify that the configuration file exists:

```cmd
dir C:\Sysmon\sysmonconfig-export.xml
```

Open Command Prompt as Administrator.

Change directories:

```cmd
cd C:\Sysmon
```

Install Sysmon:

```cmd
Sysmon64.exe -accepteula -i C:\Sysmon\sysmonconfig-export.xml
```

Verify the configuration:

```cmd
Sysmon64.exe -c
```

Verify that the Sysmon event log exists:

```cmd
wevtutil el | findstr /i sysmon
```

The expected log is:

```text
Microsoft-Windows-Sysmon/Operational
```

---

## Generate Sysmon Process Creation Events

After Sysmon is installed, run:

```cmd
systeminfo
```

```cmd
whoami /all
```

```cmd
tasklist /v
```

```cmd
wmic path win32_logicaldisk get caption,filesystem,freespace,size,volumename
```

```cmd
powershell.exe -Command "Get-Date"
```

These executions create Sysmon Event ID 1 records.

---

## View the Events

Open Event Viewer:

```cmd
eventvwr.msc
```

Navigate to:

```text
Applications and Services Logs
Microsoft
Windows
Sysmon
Operational
```

Select:

**Filter Current Log**

Filter for:

```text
1
```

Sysmon Event ID `1` is Process Creation.

Useful fields include:

- Image
- CommandLine
- User
- ProcessId
- ParentImage
- ParentCommandLine
- Hashes

---

## PowerShell.exe Detection

Sysmon captured the execution of `powershell.exe`.

The event records the executable path, command line, user, process ID, parent process, and other process information.

<img width="768" height="558" alt="16-sysmon-powershell" src="https://github.com/user-attachments/assets/7aecdea3-782a-4127-b394-75930003fbf4" />
---

## systeminfo.exe Detection

Sysmon Event ID 1 captured `systeminfo.exe`.

<img width="775" height="570" alt="17-sysmon-systeminfo" src="https://github.com/user-attachments/assets/fac7fed3-13ce-4b92-b702-505e3d16a6be" />
---

## whoami.exe Detection

Sysmon Event ID 1 captured `whoami.exe`.

<img width="754" height="562" alt="18-sysmon-whoami" src="https://github.com/user-attachments/assets/fc67b042-832d-4ac4-943d-3a202d8e0a02" />
---

## tasklist.exe Detection

Sysmon Event ID 1 captured `tasklist.exe`.

<img width="748" height="555" alt="19-sysmon-tasklist" src="https://github.com/user-attachments/assets/a5f79b45-16db-4b4f-aea3-f31ec08c5e43" />
---

## wmic.exe Detection

Sysmon Event ID 1 captured `wmic.exe`.

<img width="774" height="564" alt="20-sysmon-wmic" src="https://github.com/user-attachments/assets/d2dfb9b6-d11e-4aae-9126-cbfc9a7bd9f5" />
---

# LOLBin Detection Script

Create the script:

```text
C:\temp\Detect-LOLBins.ps1
```

Paste the following PowerShell code into the file:

```powershell
# LOLBin Detection Script - Sysmon Event ID 1

$LogName = "Microsoft-Windows-Sysmon/Operational"

$Rules = @{

    # System discovery: identifies OS/host details.
    "systeminfo.exe" = "T1082 - System Information Discovery"

    # User discovery: identifies current account and security context.
    "whoami.exe" = "T1033 - System Owner/User Discovery"

    # Process discovery: inventories running processes.
    "tasklist.exe" = "T1057 - Process Discovery"

    # WMI execution/discovery: flags WMIC process creation and queries.
    "wmic.exe" = "T1047 - Windows Management Instrumentation"

    # Script execution: flags PowerShell process creation.
    "powershell.exe" = "T1059.001 - PowerShell"

    # Decode behavior: flags Certutil execution for review of arguments.
    "certutil.exe" = "T1140 - Deobfuscate/Decode Files or Information"

    # Native command execution: flags Windows Command Shell activity.
    "cmd.exe" = "T1059.003 - Windows Command Shell"

    # Shadow-copy/direct-volume behavior: flags Vssadmin usage.
    "vssadmin.exe" = "T1006 - Direct Volume Access"

    # Proxy/network modification behavior: flags Netsh execution.
    "netsh.exe" = "T1090 - Proxy"
}

# Read Sysmon process-creation events.
# ErrorAction prevents failure when no matching events exist.

$Events = Get-WinEvent -FilterHashtable @{
    LogName = $LogName
    Id      = 1
} -ErrorAction SilentlyContinue

if (-not $Events) {
    Write-Host "No Sysmon Event ID 1 process creation events were found."
    exit
}

foreach ($Event in $Events) {

    # Convert the event to XML so individual Sysmon fields can be read.
    $Xml = [xml]$Event.ToXml()

    $Data = @{}

    foreach ($Field in $Xml.Event.EventData.Data) {
        $Data[$Field.Name] = $Field.'#text'
    }

    $Binary = [System.IO.Path]::GetFileName($Data["Image"]).ToLower()

    # Display the event if the executable matches one of the rules.
    if ($Rules.ContainsKey($Binary)) {

        [PSCustomObject]@{
            Time        = $Event.TimeCreated
            LOLBin      = $Binary
            MITRE       = $Rules[$Binary]
            User        = $Data["User"]
            Image       = $Data["Image"]
            CommandLine = $Data["CommandLine"]
            ParentImage = $Data["ParentImage"]
        }
    }
}
```

Run the script:

```cmd
powershell.exe -File C:\temp\Detect-LOLBins.ps1
```

The script searches Sysmon Event ID 1 process-creation events and compares each executable against the LOLBin list.

For matching processes it displays:

- Time
- LOLBin
- MITRE ATT&CK mapping
- User
- Image path
- Command line
- Parent image

<img width="1225" height="526" alt="21-detection-script-output" src="https://github.com/user-attachments/assets/e00f2da7-069e-44e7-a5af-a579fae4b294" />
---

# Threat Report

## Executive Summary

Living-off-the-land binaries are legitimate operating-system utilities that can be repurposed by threat actors for malicious activity.

Because these programs are already installed and trusted on Windows systems, their execution can blend into normal administrative activity and reduce the need for custom malware.

The Volt Typhoon activity examined in this lab used native tools including WMIC, PowerShell, Netsh, Certutil, Ntdsutil, and other Windows utilities.

Because normal use of these programs is not automatically malicious, defenders need to examine command-line arguments, parent processes, users, network behavior, and other context.

---

## LOLBin Documentation

The Task 1 section documents the selected LOLBins, including:

- Full executable path
- Legitimate purpose
- Abuse method
- MITRE ATT&CK mapping

---

## Execution Evidence

Task 2 contains discovery and reconnaissance commands along with screenshots of their output.

Task 3 contains benign demonstrations of execution, download, decoding, Volume Shadow Copy inspection, and network forwarding.

Task 4 contains Sysmon Event ID 1 evidence showing executions of:

- PowerShell
- Systeminfo
- Whoami
- Tasklist
- WMIC

---

## Detection Recommendations

Organizations should enable detailed process-creation logging to identify suspicious LOLBin activity.

Sysmon Event ID `1` records process creation and provides information including:

- Process image
- Command line
- User
- Parent process
- Hashes

Windows Security Event ID `4688` should also be enabled through Audit Process Creation with command-line logging enabled.

WMI and PowerShell logging should receive additional attention because both provide powerful execution capabilities.

Detection should focus on the command being executed and its context instead of alerting only because a legitimate binary ran.

Examples that deserve additional investigation include:

- `wmic.exe` creating `cmd.exe`
- PowerShell downloading remote content
- `netsh.exe` creating PortProxy rules
- `vssadmin.exe` accessing shadow-copy information

---

## Mitigation Recommendations

Application allowlisting and least-privilege policies can restrict unnecessary use of high-risk LOLBins while still allowing required administrative functionality.

PowerShell, WMI, command-line, and Sysmon logging should be enabled and forwarded to a centralized logging system.

Group Policy can be used to enable process-creation auditing and command-line logging.

High-risk utilities such as Ntdsutil, WMIC, Certutil, Vssadmin, and Netsh should be monitored for unusual:

- Arguments
- Users
- Parent processes
- Execution locations
- Network destinations

These utilities should not automatically be blocked in every environment because legitimate Windows administration may depend on them.

---

# Task 4 Questions

## 1. Which LOLBin would be hardest to detect with standard logging?

WMIC would be one of the hardest to detect using standard logging.

WMI is a legitimate administrative framework that can operate locally or remotely, which allows its activity to resemble normal system administration.

The advisory also explains that WMI tracing is not enabled by default. Without additional logging, the exact commands and associated user activity may not always be available.

---

## 2. What is the trade-off between blocking LOLBin execution and breaking legitimate system functionality?

LOLBins are legitimate Windows utilities.

Blocking PowerShell, WMIC, Netsh, Certutil, and similar tools may prevent some attacker techniques, but it can also interfere with administrators, applications, scripts, and troubleshooting.

A better approach is to combine:

- Least privilege
- Application allowlisting
- Process logging
- Command-line monitoring
- Normal-use baselining

This makes it possible to identify suspicious use without automatically blocking legitimate administration.

---

## 3. How would you prioritize which LOLBins to monitor first?

LOLBins should be prioritized based on the potential impact of their abuse and how unusual their legitimate use is in the environment.

For this lab, the highest-priority tools would include:

- Ntdsutil
- WMIC
- PowerShell
- Certutil
- Vssadmin
- Netsh

These tools can be used for credential access, command execution, file transfer or decoding, protected-data access, or network redirection.

Normal use should first be baselined so defenders can identify unusual commands, users, parent processes, and execution locations instead of alerting every time one of the binaries runs.