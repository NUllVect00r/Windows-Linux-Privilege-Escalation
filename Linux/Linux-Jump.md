# TryHackMe — Linux Jump
## Linux Privilege Escalation: From Anonymous FTP to Root

**Platform:** TryHackMe  
**Room:** [Linux Jump](https://tryhackme.com/room/jump)  
**Category:** Linux Privilege Escalation  
**Author:** NUllVect00r

---

## 1. Introduction

Linux Jump is a hands-on Linux privilege escalation lab that demonstrates how multiple security misconfigurations can be chained to move from an initial low-privileged foothold to higher-privileged accounts.

The assessment focuses on several common Linux privilege escalation techniques:

- Anonymous FTP access and insecure file-processing workflows.
- Cron job misconfigurations.
- Writable scripts executed by privileged users.
- PATH hijacking.
- Insecure `sudo` permissions.
- GTFOBins-based privilege escalation.

### Recorded Privilege Escalation Chain

```text
Anonymous FTP
     |
     v
recon_user
     |
     v
dev_user
     |
     v
monitor_user
     |
     v
ops_user
     |
     v
root
```

The lab demonstrates how seemingly unrelated configuration weaknesses can combine into a complete privilege escalation path.

---

## 2. Reconnaissance and Enumeration

The first step was identifying the target's exposed services and available attack surface.

An Nmap scan was performed:

```bash
nmap -sC -sV <TARGET_IP> -p- --min-rate 1000
```

### Command Breakdown

| Option | Description |
|---|---|
| `-sC` | Runs Nmap's default scripts. |
| `-sV` | Detects service versions. |
| `-p-` | Scans all TCP ports. |
| `--min-rate 1000` | Sets a minimum packet sending rate. |

The results revealed an FTP service that allowed anonymous access.

This was the first interesting finding because anonymous FTP can expose files or provide an entry point when write permissions are incorrectly configured.

---

## 3. Initial Access — Anonymous FTP to recon_user

### 3.1 Anonymous FTP Enumeration

The FTP service was accessed using anonymous authentication:

```bash
ftp <TARGET_IP>
```

After connecting, the available directories and files were enumerated.

The `/incoming` directory was particularly interesting because it allowed file uploads.

### 3.2 Identifying the File-Processing Mechanism

The available README file provided an important clue: files uploaded into the incoming directory were automatically processed and executed.

This indicated that the upload mechanism was not simply storing files. It was connected to an automated processing workflow.

An insecure file-processing mechanism can become an initial access vector when untrusted uploaded content is executed without proper validation.

### 3.3 Obtaining the Initial Shell

The lab's FTP upload workflow was used to establish the initial foothold as:

```text
recon_user
```

After obtaining the shell, the terminal interaction was improved using Python:

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

This provided a more usable interactive shell.

### 3.4 Account and Group Enumeration

The current identity and group memberships were checked:

```bash
id
```

The output showed that `recon_user` belonged to the following groups:

```text
recon_user
dev_user
devops
```

This information was important because group memberships can grant access to files and directories that are otherwise unavailable to ordinary users.

**Security Lesson:** Anonymous FTP access combined with automatic execution of uploaded files can create a serious security risk.

**Defensive Recommendations:**
- Disable anonymous FTP unless explicitly required.
- Never execute uploaded files automatically.
- Validate uploaded content.
- Restrict write permissions on upload directories.
- Process untrusted files using isolated, low-privileged accounts.

---

## 4. Cron Job Misconfiguration — recon_user to dev_user

Linux cron jobs are frequently used for scheduled maintenance and automation.

However, scripts executed by privileged accounts can become an escalation path when lower-privileged users are allowed to modify them.

### 4.1 Enumerating Scheduled Processes

The `pspy64` tool was used to monitor processes without requiring root privileges.

This helped identify commands and scripts executed automatically by the system.

During enumeration, the following script was observed:

```text
/opt/dev/backup.sh
```

The script was being executed under the `dev_user` account.

### 4.2 Inspecting Script Permissions

The file permissions were examined:

```bash
ls -l /opt/dev/backup.sh
```

The investigation revealed that the script was writable by the `dev_user` group.

Since `recon_user` was already a member of that group, it had the ability to modify the script.

This created a privilege escalation opportunity because a script executed by another account could be modified by the current user.

### 4.3 Understanding the Vulnerability

The weakness depended on three conditions:

1. The script was executed automatically.
2. The script ran under the `dev_user` account.
3. The current user had permission to modify it.

When a privileged scheduled script is writable by a lower-privileged user, the user may be able to influence what executes during the next scheduled run.

The lab workflow used this misconfiguration to obtain access as:

```text
dev_user
```

The new account context was verified:

```bash
whoami
```

**Security Impact:** Writable scripts executed by other accounts can allow unauthorized command execution under the script's execution identity.

**Defensive Recommendations:**
- Restrict write permissions on cron scripts.
- Review group memberships.
- Ensure scheduled scripts are owned and controlled by trusted administrators.
- Audit cron jobs and their execution identities.

---

## 5. PATH Hijacking — dev_user to monitor_user

### 5.1 Discovering the Healthcheck Service

Further process monitoring with `pspy64` revealed a recurring health-check process associated with a systemd service.

The service executed a script that called:

```bash
ps aux
```

The important detail was that the script relied on the command name rather than an absolute executable path.

### 5.2 Inspecting the PATH Environment

The service configuration exposed the following PATH:

```text
/opt/dev/bin:/usr/local/bin:/usr/bin
```

The directory `/opt/dev/bin` appeared before the standard system directories.

This ordering was significant.

When a command is executed without specifying its absolute path, Linux searches the directories listed in PATH in order.

Therefore, if an attacker can place a malicious executable with the same name in an earlier writable directory, it may be executed instead of the legitimate system binary.

### 5.3 Identifying the Writable Directory

The directory permissions were investigated:

```bash
ls -ld /opt/dev/bin
```

The executable lookup order and directory permissions revealed an opportunity to influence the command resolution process.

The existing `ps` command was the relevant target because the service script invoked it without an absolute path.

### 5.4 Understanding PATH Hijacking

Consider the following command:

```bash
ps aux
```

Linux searches each directory in PATH until it finds an executable named `ps`.

Because `/opt/dev/bin` appeared first, a writable executable in that location could take precedence over the legitimate binary.

This is known as **PATH Hijacking**.

The lab workflow used this weakness to obtain a shell under:

```text
monitor_user
```

The resulting identity was verified:

```bash
whoami
```

**Security Impact:** A privileged process that relies on an attacker-influenced PATH may execute an unintended binary.

**Defensive Recommendations:**
- Use absolute executable paths in privileged scripts.
- Ensure privileged PATH directories are not writable by untrusted users.
- Avoid inheriting user-controlled environment variables in privileged processes.
- Audit systemd service configurations.

---

## 6. Sudo Misconfiguration — monitor_user to ops_user

After obtaining access as `monitor_user`, the next step was to inspect the account's sudo permissions.

### 6.1 Enumerating Sudo Permissions

The following command was executed:

```bash
sudo -l
```

The output revealed that `monitor_user` could execute:

```text
/usr/local/bin/deploy.sh
```

as `ops_user` without requiring a password.

The relevant permission was:

```text
(ops_user) NOPASSWD: /usr/local/bin/deploy.sh
```

This was an important finding because sudo permissions can allow a user to execute specific commands under another account.

### 6.2 Inspecting the Deployment Script

The script was inspected:

```bash
cat /usr/local/bin/deploy.sh
```

During the investigation, it was found that the deployment script invoked another helper script:

```text
/opt/app/deploy_helper.sh
```

The permissions of the helper script were checked:

```bash
ls -l /opt/app/deploy_helper.sh
```

The investigation showed that `monitor_user` could modify this helper script.

### 6.3 Understanding the Misconfiguration

The security issue resulted from the combination of:

1. A sudo rule allowing execution of `deploy.sh` as `ops_user`.
2. The deployment script invoking another helper script.
3. The helper script being writable by `monitor_user`.

Even though the sudo rule only authorized a specific deployment script, the writable helper script created an opportunity to influence what happened when the authorized command ran.

### 6.4 Lab Result

The deployment workflow was used to obtain access as:

```text
ops_user
```

The account transition was verified:

```bash
whoami
```

**Security Impact:** Sudo permissions combined with writable scripts can allow users to execute unintended commands under another account.

**Defensive Recommendations:**
- Review sudoers rules carefully.
- Avoid granting unnecessary NOPASSWD permissions.
- Restrict write permissions on scripts called by privileged commands.
- Audit dependencies and helper scripts.
- Use absolute paths and trusted ownership for deployment scripts.

---

## 7. Final Privilege Escalation — ops_user to root

The final stage involved inspecting the sudo permissions available to `ops_user`.

### 7.1 Enumerating Sudo Permissions

The following command was executed:

```bash
sudo -l
```

The output revealed:

```text
(root) NOPASSWD: /usr/bin/less
```

This meant that `ops_user` could execute the `less` utility as root without entering a password.

### 7.2 Understanding the Risk

`less` is normally a terminal-based file viewer.

However, some interactive utilities provide features that can execute shell commands or launch external programs.

When such a utility is permitted to run as root, these features may create a path to a root shell.

### 7.3 GTFOBins

The technique was identified through the GTFOBins project, which documents how legitimate Unix binaries can be abused when granted excessive privileges.

Reference:

https://gtfobins.github.io/gtfobins/less/

The relevant GTFOBins technique uses the interactive command functionality of `less`.

### 7.4 Obtaining Root Access

The authorized sudo permission was used to launch the utility:

```bash
sudo /usr/bin/less /etc/hosts
```

From inside `less`, the documented shell escape was used:

```text
!/bin/sh
```

The resulting identity was verified:

```bash
whoami
```

Expected output:

```text
root
```

This confirmed successful privilege escalation to the root account.

**Security Impact:** Allowing unrestricted execution of interactive utilities as root can provide a path to a privileged shell.

**Defensive Recommendations:**
- Avoid granting unrestricted sudo access to interactive utilities.
- Review sudoers entries against GTFOBins.
- Prefer narrowly scoped administrative commands.
- Apply the principle of least privilege.

---

## 8. Flags and Evidence

The following flags were recorded during the lab:

| Stage | Flag |
|---|---|
| Flag 1 | `THM{5a3f1c92-7b4e-4d91-8c2a-1f6e9b2a4c11}` |
| Flag 2 | `THM{8d2b7a41-3f9c-4e55-b1a2-6c7d9e8f0123}` |
| Flag 3 | `THM{c1e9a7b3-2d44-4a88-9f7e-3b6c2d5a9f77}` |
| Flag 4 | `THM{f7a2c9d1-6e33-4b55-8d11-9c0a7b2e4d88}` |
| Root Flag | Not included |

**Note:** The root flag is intentionally omitted because its exact value is not available in the recorded notes.

---

## 9. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port scanning and service enumeration |
| FTP Client | Anonymous FTP access and file enumeration |
| pspy64 | Monitoring scheduled processes |
| Linux Shell | Command execution and system enumeration |
| `id` | User and group enumeration |
| `ls` | File and directory permission inspection |
| `whoami` | Verifying the current account |
| `sudo` | Enumerating and using authorized sudo permissions |
| GTFOBins | Identifying security risks in permitted binaries |

---

## 10. Key Takeaways

1. **Anonymous FTP can expose more than files.** Insecure upload-processing mechanisms can create an initial access path.
2. **Cron jobs must be audited carefully.** A writable script executed by another account can create a privilege escalation opportunity.
3. **PATH order matters.** Privileged scripts should not rely on command resolution through an untrusted or writable directory.
4. **Group membership is security-relevant.** A user's group memberships may grant access to sensitive scripts and directories.
5. **Sudo permissions require careful review.** Even a single permitted binary can create significant security exposure.
6. **Interactive utilities can be dangerous when run as root.** GTFOBins is useful for understanding the security implications of these permissions.
7. **Privilege escalation is often a chain.** Several individually overlooked misconfigurations can combine into a complete compromise.

---

## Conclusion

Linux Jump demonstrates how privilege escalation can occur through a combination of weak file permissions, insecure automation, environment configuration, and excessive sudo privileges.

The assessment progressed from anonymous FTP access to `recon_user`, then through `dev_user`, `monitor_user`, and `ops_user`, ultimately reaching root.

Each transition highlighted a different aspect of Linux security:

- Untrusted file-processing workflows.
- Writable scripts executed by other accounts.
- PATH-based command resolution.
- Sudo misconfigurations.
- Abuse of interactive system utilities.

The most important lesson is that privilege escalation does not always require exploiting a software vulnerability. In many cases, insecure configurations and excessive permissions are enough to create a complete attack path.

---

**Disclaimer:** This write-up documents techniques performed in an authorized TryHackMe lab environment for educational purposes only. Do not test these techniques against systems without explicit permission.
