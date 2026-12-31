# TryHackMe — Windows Jump | Windows Privilege Escalation

> **Platform:** TryHackMe  
> **Room:** [Windows Jump](https://tryhackme.com/room/windowsjump)  
> **Category:** Windows Privilege Escalation  
> **Lab chain:** `guest → thmuser → notadmin → svcadmin → SYSTEM`  
> **Evidence note:** The first three account transitions were documented in the lab. The final scheduled-task escalation must be described carefully: local enumeration showed that the identified `CleanupTemporaryState` task did **not** directly execute `C:\Windows\Tasks\cleanup.bat`.

## Overview

Windows Jump demonstrates how weak SMB permissions, exposed credentials, insecure service-file permissions, and scheduled-task configuration can create a privilege-escalation path.

The intended account progression is:

```text
guest → thmuser → notadmin → svcadmin → NT AUTHORITY\SYSTEM
```

## 1. Reconnaissance

The target used during the recorded lab session was:

```text
Target: 10.67.171.235
Attacker VPN address: 192.168.192.6
Operating system: Windows Server 2019 (build 10.0.17763.1821)
```

An initial scan was used to identify exposed Windows services. The key services included SMB, RPC/NetBIOS, and RDP.

```bash
nmap -sC -sV -p- <TARGET_IP>
```

## 2. Initial Access — Guest to `thmuser`

SMB shares were enumerated using NetExec:

```bash
nxc smb <TARGET_IP> -u 'Guest' -p '' --shares
```

Guest access exposed a share named `Public`. The share was accessed using:

```bash
smbclient //<TARGET_IP>/Public -U 'Guest'
```

After connecting, the contents were listed and `welcome.txt` was downloaded:

```text
ls
get welcome.txt
```

The file contained credentials for the `thmuser` account. Those credentials were used to establish an interactive session through RDP.

The first flag was retrieved from the `thmuser` desktop.

**Flag 1**

```text
THM{5mb_cr3d5_1n_th3_5h4r3}
```

## 3. `thmuser` → `notadmin` — Winlogon AutoLogon Credentials

The Windows Winlogon registry configuration was inspected:

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
```

The AutoLogon configuration exposed credentials associated with `notadmin`, including the configured username and password.

The recovered credentials were used with the built-in `runas` utility:

```cmd
runas /user:PRIVESC\notadmin cmd.exe
```

The new command prompt was verified with:

```cmd
whoami
```

The second flag was retrieved from the `notadmin` desktop.

**Flag 2**

```text
THM{w1nl0g0n_cr3ds_3xpo5ed}
```

## 4. `notadmin` → `svcadmin` — Insecure Service Executable Permissions

Service enumeration identified `THMSvc` running under the `svcadmin` account.

```cmd
wmic service get name,pathname,startname
```

The service configuration was checked:

```cmd
sc.exe qc THMSvc
```

The service executable was located at:

```text
C:\Windows\THMSVC\svc.exe
```

Permissions were inspected:

```cmd
icacls C:\Windows\THMSVC\svc.exe
```

The output showed that `notadmin` had Full Control over the executable. This was the relevant misconfiguration: a lower-privileged user could modify a binary that would be launched by a service configured to run as `svcadmin`.

The service-permission weakness was used in the lab to obtain a session as `svcadmin`. The resulting identity was checked with:

```cmd
whoami
```

Expected account:

```text
PRIVESC\svcadmin
```

The third flag was retrieved from the `svcadmin` desktop.

**Flag 3:** Captured in the lab; insert the exact value from the original flag output before publication.

## 5. `svcadmin` — Scheduled-Task Investigation Toward SYSTEM

The next investigation focused on scheduled tasks and writable scripts.

The following file was found:

```text
C:\Windows\Tasks\cleanup.bat
```

Its contents were:

```bat
@echo off
del /Q /F "%TEMP%\*.tmp" 2>nul
```

Permissions were inspected:

```cmd
icacls C:\Windows\Tasks\cleanup.bat
```

The output showed that `svcadmin` had Modify permissions over the batch file.

This finding alone did **not** prove privilege escalation. A writable script only creates a viable escalation path if a sufficiently privileged process or scheduled task actually executes that script.

The scheduled task named `CleanupTemporaryState` was inspected:

```cmd
schtasks /query /tn "\Microsoft\Windows\ApplicationData\CleanupTemporaryState" /fo LIST /v
```

The recorded task action was:

```text
%windir%\system32\rundll32.exe Windows.Storage.ApplicationData.dll,CleanupTemporaryState
```

Additional PowerShell task enumeration also showed that this task invoked `rundll32.exe`, rather than `cleanup.bat`.

Therefore, the local evidence did **not** establish that `CleanupTemporaryState` executed the writable batch file. The relationship between the writable file and a SYSTEM-level task remained unconfirmed in the user's recorded session.

**Flag 4 / SYSTEM:** Do not claim this stage as locally verified unless the actual SYSTEM session and final flag output are available.

## 6. Network Setup Notes

The recorded lab used the following network details:

```text
Kali VPN IP: 192.168.192.6
Existing reverse-shell listener: 8888
Python HTTP server: 8081
```

The Windows target successfully reached the Kali HTTP server. Connectivity was checked from Windows with:

```powershell
Test-NetConnection 192.168.192.6 -Port 8081
```

The result included:

```text
TcpTestSucceeded : True
```

A separate payload was generated with `msfvenom` for port `4448`, but the available session record does not establish that it was executed successfully or that a SYSTEM shell connected to that listener.

## 7. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Service enumeration |
| NetExec | SMB share enumeration |
| `smbclient` | Guest share access |
| RDP client | Interactive Windows access |
| WinPEAS | Windows privilege-escalation enumeration |
| Registry query | Winlogon AutoLogon inspection |
| `runas` | Starting a process as another user |
| `wmic` / `sc.exe` | Service enumeration |
| `icacls` | File and directory permission inspection |
| `schtasks` / PowerShell | Scheduled-task enumeration |
| Python HTTP server | File transfer |
| Netcat / Metasploit | Lab listener and payload workflow |

## 8. Findings and Defensive Recommendations

| Finding | Recommendation |
|---|---|
| Guest-accessible SMB share | Disable Guest access and restrict share permissions. |
| Credentials exposed in a public share | Remove secrets from shared files and rotate exposed credentials. |
| AutoLogon credentials in Winlogon | Avoid plaintext AutoLogon credentials; use safer credential-management controls. |
| Writable service executable | Restrict service binary and directory write permissions to trusted administrators. |
| Writable script with unclear execution path | Audit scheduled-task actions and verify every referenced script and executable. |
| Excessive account permissions | Apply least privilege and review local group membership. |

## 9. Key Takeaways

- SMB enumeration can reveal accessible shares and information that enables initial access.
- Credentials stored in configuration locations must be treated as sensitive.
- Service executables should never be writable by lower-privileged accounts.
- A writable script is not automatically exploitable; its execution context and trigger must be verified.
- Scheduled-task enumeration must inspect the actual action, not rely only on a suggestive task name.
- Distinguish between a confirmed privilege transition and an escalation hypothesis.

## Conclusion

Windows Jump demonstrates how several Windows configuration weaknesses can be investigated and chained during a privilege-escalation assessment. The strongest lesson from the final stage is the importance of validating execution paths: file permissions, task names, and privilege levels must be connected by evidence before claiming SYSTEM-level execution.

---

*This write-up documents an authorised TryHackMe lab. Credentials, passwords, and unverified flag values have intentionally been omitted.*

**Before publishing:** insert the exact Flag 3 value and add Flag 4 only if the SYSTEM session and flag were verified in the lab.
