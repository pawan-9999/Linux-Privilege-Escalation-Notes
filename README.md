# Linux-Privilege-Escalation-Notes
Privilege escalation is the process of gaining elevated access to resources that are normally protected from an application or user. In Linux environments, this typically involves moving from a low-privileged user to root by exploiting misconfigurations, weak permissions, or vulnerable services.
🔐 Linux Privilege Escalation — Notes

Platform: TryHackMe

📌 Overview

Privilege escalation is the process of gaining elevated access to resources that are normally protected from an application or user. In Linux environments, this typically involves moving from a low-privileged user to root by exploiting misconfigurations, weak permissions, or vulnerable services.

🔎 1. Enumeration (Most Critical Phase)

Effective enumeration is the foundation of successful privilege escalation.

Key Areas:

System Information → uname -a, /etc/os-release
User & Group Info → id, whoami, /etc/passwd
Running Processes → ps aux
Installed Packages → dpkg -l, rpm -qa
Network Info → netstat -tulnp, ss -tuln
File Permissions → find / -perm -4000 2>/dev/null

⚠️ Insight: 80% of privilege escalation success depends on thorough enumeration.

⚙️ 2. SUID & SGID Exploitation
SUID binaries run with the file owner’s privileges (often root).
Misconfigured binaries can be abused to execute commands as root.

Example:

find / -perm -4000 2>/dev/null

✔️ Check against known exploitation vectors (e.g., GTFOBins).

⏰ 3. Cron Jobs Exploitation
Scheduled tasks running as root can be exploited if:
Scripts are writable
Paths are insecure
Wildcards are improperly used

Attack Vector:

Modify script → Wait for execution → Gain root shell
🛣️ 4. PATH Variable Hijacking
If a script runs commands without absolute paths:
echo $PATH
Attacker can place malicious binaries in writable directories.
🔑 5. Weak File Permissions
Writable system files → /etc/passwd, /etc/shadow
Misconfigured sensitive files allow privilege abuse.

✔️ Example:

ls -la /etc/passwd
🧠 6. Linux Capabilities Abuse
Capabilities allow fine-grained privileges without full root access.

Check:

getcap -r / 2>/dev/null

✔️ Misconfigured capabilities (e.g., cap_setuid) can lead to root access.

🔄 7. Exploiting Running Services
Services running as root may contain:
Misconfigurations
Vulnerable versions
Weak file handling

✔️ Check:

ps aux
🧩 8. Kernel Exploits
Outdated kernels may contain known vulnerabilities.

Check:

uname -r

✔️ Use tools like:

Linux Exploit Suggester
Searchsploit

⚠️ Use as last resort (can crash system).

🛠️ Key Tools Used
LinPEAS
LinEnum
GTFOBins
Searchsploit
🎯 Key Takeaways
Enumeration is the most critical step.
Misconfigurations are more common than exploits.
Always check multiple vectors — never rely on one method.
Real-world privilege escalation requires patience, logic, and persistence.
🚀 Conclusion

This hands-on lab from TryHackMe provided practical exposure to real-world Linux privilege escalation techniques. It strengthened my ability to identify vulnerabilities, analyze systems, and escalate privileges systematically in penetration testing scenarios.
