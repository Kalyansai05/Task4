Penetration Test Report --- Metasploitable2 (README)
==================================================

> **Important:** All testing described in this repository was carried out **only** on an intentionally vulnerable virtual machine (Metasploitable2) within an isolated lab environment owned or authorized for testing by the assessor. Do **not** run the commands in production or against systems you do not own or have explicit written permission to test.

* * * * *

Summary / Objective
-------------------

This README documents a hands‑on penetration test performed against the Metasploitable2 vulnerable machine (IP `192.168.1.3` in this report). The goal of this assessment was to demonstrate a full vulnerability assessment and exploitation workflow: Reconnaissance → Scanning → Exploitation → Post‑exploitation → Remediation recommendations.

This document contains:

-   Environment & prerequisites

-   Exact commands used (with explanations)

-   Expected results and how to interpret them

-   Post‑exploitation actions and evidence collection

-   Remediation & hardening guidance

-   Repository structure and submission checklist

* * * * *

Environment & Prerequisites
---------------------------

**Test bed:**

-   Attacker machine: Kali Linux (or another pentest distro) with Metasploit Framework, Hydra, Nmap, Telnet, Netcat, John the Ripper installed.

-   Target machine: Metasploitable2 VM (intentionally vulnerable) --- IP used in this exercise: `192.168.1.3`.

**Tools used:**

-   `nmap` --- network and service scanner

-   `msfconsole` --- Metasploit Framework

-   `hydra` --- password brute force tool

-   `telnet` / `ssh` --- remote connectivity

-   `netcat` (nc) --- listening & reverse shells

-   `john` / `unshadow` --- password cracking (if hashes extracted)

**Repository items (suggested):**

-   `screenshots/` --- images captured during the test (evidence)

-   `commands.txt` --- raw command history used during the assessment

-   `report.pdf` --- final written report for submission

-   `mitigations.md` --- step‑by‑step hardening and patching guidance

* * * * *

Pre‑engagement & Legal Notice
-----------------------------

Before any penetration test, ensure you have written authorization. The commands and techniques described here are for educational purposes and for use only in your own lab. Misuse may be illegal and unethical.

* * * * *

Reconnaissance & Scanning
-------------------------

### Command(s):

65 nmap -sV -p 1-1000 192.168.1.3

70 nmap -sV -p 1-1000 192.168.1.3

68 ping 192.168.1.3

### Purpose & Explanation

1.  `ping 192.168.1.3` --- Verifies the target is reachable on the network.

2.  `nmap -sV -p 1-1000 192.168.1.3` --- Performs a TCP port scan of ports 1--1000 and attempts service/version detection (`-sV`). This identifies open ports and the services running on them and their versions (important for matching known exploits).

### Expected Output (example)

-   Ports commonly found on Metasploitable2: 21 (ftp vsftpd 2.3.4), 22 (ssh OpenSSH), 23 (telnet), 80 (http Apache), 139/445 (samba), 3306 (mysql), etc.

-   The `-sV` output will include service banners; note versions for exploit lookup.

### Notes

Record the open ports and service versions --- these drive the next step (exploit selection).

* * * * *

Service Interaction & Manual Checks
-----------------------------------

### Command(s):

66 ssh msfadmin@192.168.1.3

67 telnet 192.168.1.3

73 telnet 192.168.1.3

### Purpose & Explanation

-   `ssh msfadmin@192.168.1.3` --- Attempt interactive SSH connection with known default Metasploitable account `msfadmin`. This step checks for weak/default credentials and helps verify service behavior.

-   `telnet 192.168.1.3` --- Connect to Telnet if open to observe banners and interactive login prompts. Telnet is insecure (clear text) and is intentionally present on Metasploitable2 to demonstrate weaknesses.

### Expected Output

-   Telnet shows text banners and possibly a login prompt. SSH may accept a known weak/default credential in certain lab configurations.

* * * * *

Automated Password Attacks (Brute Force)
----------------------------------------

### Command(s):

71 hydra -L demo.txt -P demo.txt 192.168.1.3 ftp -t 4

72 hydra -L demo.txt -P demo.txt 192.168.1.3 telnet -t 4

### Purpose & Explanation

-   `hydra` is used here to attempt credential brute force against FTP and Telnet services.

-   `-L demo.txt` specifies the username list (one username per line).

-   `-P demo.txt` specifies the password list.

-   `-t 4` runs 4 parallel tasks to speed up the attack.

### Sample Result Interpretation

-   If Hydra reports a valid credential pair, record it as proof of weak credentials.

-   Example successful result: `ftp: 192.168.1.3:21 login: msfadmin password: msfadmin`.

### Mitigation Notes

-   Enforce strong passwords and account lockout policies; disable or firewall insecure services like Telnet; use rate limiting and multi‑factor authentication on exposed admin services.

* * * * *

Metasploit Exploitation Workflow
--------------------------------

Below are the Metasploit console commands and the meaning behind each step. This correspond to your command history lines 1--13.

### Commands & What They Do

1 search vsftpd exploit

2 use 0

3 options

4 set RHOSTS 192.168.1.3

5 run

6 back

7 search multi samba usermap

8 search multi samba user

9 use 2

10 options

11 set RHOSTS 192.168.1.3

12 run

13 history

### Step‑by‑step Explanation

1.  `search vsftpd exploit` --- Searches Metasploit's module database for modules related to `vsftpd` (commonly `exploit/unix/ftp/vsftpd_234_backdoor`).

2.  `use 0` --- Selects the first search result (index `0`). `use` loads the exploit module into the workspace.

3.  `options` --- Shows required and optional configuration parameters for the loaded exploit (e.g., `RHOSTS`, `RPORT`, `LHOST`, `PAYLOAD`, etc.). Always review options before running.

4.  `set RHOSTS 192.168.1.3` --- Sets the target host(s) for the exploit. `RHOSTS` accepts a single IP, range or CIDR.

5.  `run` --- Launches the exploit against the configured `RHOSTS`.

6.  `back` --- Returns to the Metasploit root context to perform another search or module selection.

7.  `search multi samba usermap` and `8 search multi samba user` --- Additional searches looking for Samba-related modules (example: `auxiliary/scanner/smb/*` or `exploit/multi/samba/*`).

8.  `use 2` --- Loads the search result at index 2 from the last search.

9.  `options` --- Again inspect module options for the selected Samba module.

10. `set RHOSTS 192.168.1.3` --- Configure target.

11. `run` --- Execute the Samba module.

12. `history` --- Lists the Metasploit CLI command history for logging and reproducibility.

### Typical Outcomes

-   For `vsftpd_234_backdoor` exploit: a simple command shell session is usually opened because the vsftpd 2.3.4 backdoor provides an unauthenticated root shell in this intentionally vulnerable build.

-   For Samba modules: depending on the module, it can enumerate shares, exploit writeable shares, or leverage known Samba vulnerabilities for RCE.

* * * * *

Post‑Exploitation (Common Commands & Evidence Collection)
---------------------------------------------------------

After obtaining a session (shell or meterpreter), follow these safe post‑exploitation steps to gather system information and evidence for the report. **Always avoid destructive commands.**

### Useful Commands (Meterpreter / Shell)

-   `sessions` --- List active Metasploit sessions.

-   `sessions -i <id>` --- Interact with a session.

-   `background` --- Background an interactive session to return to the msfconsole prompt.

-   `sessions -K <id>` or `sessions -K` --- Kill a single or all sessions (used to clean up).

-   `sysinfo` (meterpreter) --- Get OS and architecture details.

-   `whoami`, `id` --- Identify the current user context.

-   `uname -a` --- Kernel and system information.

-   `pwd` / `ls -la` --- Current directory and file listing.

-   `hashdump` (meterpreter, requires privileges) --- Dump password hashes from `/etc/shadow`.

-   `ps` / `ps aux` --- List processes (for pivoting or process migration).

### Evidence to Collect

-   Output of `sysinfo`, `whoami`, `uname -a` saved to text files in `screenshots/` or `evidence/`.

-   Screenshots of shells, successful Hydra output, and successful exploit console messages.

-   Metasploit `history` output and module options used.

* * * * *

Session Management (Create / Interact / Delete)
-----------------------------------------------

**List sessions:**

sessions

**Interact with session 1:**

sessions -i 1

**Background current session:** inside session run:

background

or press `CTRL+Z`.

**Kill a single session:**

sessions -K 1

**Kill all sessions:**

sessions -K

Record session IDs and timestamps in your report for traceability.

* * * * *

Password Cracking (If Hashes Are Obtained)
------------------------------------------

**Extract hashes (example):**

-   On a compromised system, if you can access `/etc/shadow` and `/etc/passwd`, use `unshadow` to combine them:

unshadow /etc/passwd /etc/shadow > crack.txt

-   Use John the Ripper to crack:

john crack.txt

john --show crack.txt # display cracked accounts

**Important:** Only perform cracking on hashes from systems you are authorized to test.

* * * * *

Remediation & Hardening Recommendations
---------------------------------------

For each finding, provide actionable remediation steps. Examples below address the commands and weaknesses discovered in this assessment.

1.  **Disable insecure services (Telnet, FTP)**

    -   Remove or disable Telnet and vsftpd if not required.

    -   Use SSH with key authentication instead of Telnet.

2.  **Patch and update software**

    -   Apply vendor patches to remove known backdoors and vulnerabilities (e.g., upgrade vsftpd to non‑vulnerable versions).

3.  **Strong authentication & account policies**

    -   Enforce strong passwords, lockout policies, and multifactor authentication for administrative accounts.

4.  **Network segmentation & firewalling**

    -   Restrict access to administrative services to trusted networks only.

5.  **Monitoring & intrusion detection**

    -   Deploy host and network based IDS/IPS and log forwarding to a central SIEM. Monitor for brute force attempts and unusual login patterns.

6.  **Remove default credentials / insecure accounts**

    -   Ensure no default or well‑known demo accounts are present on production systems.
