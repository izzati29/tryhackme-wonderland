TryHackMe Report: Wonderland
	
Room	Wonderland
Platform	TryHackMe
Room URL	https://tryhackme.com/room/wonderland
Difficulty	Medium
Name	Izzati
Date Completed	DD/MM/YYYY
Target IP	10.49.139.82
Attacker Machine	AttackBox / Kali Linux

1. Objective

Gain initial access to the target machine, escalate privileges, and capture the user.txt and root.txt flags.

2. Tools Used
Tool	Purpose
Nmap	Port and service scanning
Gobuster / ffuf	Web directory enumeration
Browser / curl	Manual web inspection
SSH	Remote access

1. Reconnaissance

Ran an Nmap scan against the target:

bash
nmap -sC -sV 10.49.139.82

Results: 

Port	Service	Version
22/tcp	SSH	OpenSSH 7.6p1 Ubuntu
80/tcp	HTTP	Golang net/http server — page title: "Follow the white rabbit."

2. Web Enumeration

Viewed the page source of http://10.49.139.82/ — no visible clues in the rendered page, but directory brute-forcing revealed a hidden path.

bash
gobuster dir -u http://10.49.139.82 -w /usr/share/wordlists/dirb/common.txt

Gobuster directory enumeration

Found /r — following the Alice-in-Wonderland theme, each subsequent directory level spelled out a word, one letter at a time:

/r → /r/a → /r/a/b → /r/a/b/b → /r/a/b/b/i → /r/a/b/b/i/t

At /r/a/b/b/i/t/, the page title changed to "Enter wonderland". Viewing the page source revealed a hidden <p style="display:none"> element containing credentials:

alice:HowDothTheLittleCrocodileImproveHisShiningTail

Hidden credentials in page source

3. Initial Foothold — SSH as alice
bash
ssh alice@10.49.139.82

SSH login as alice

Logged in successfully using the credentials found above.

4. Privilege Escalation — alice → rabbit

Checked sudo permissions:

bash
sudo -l

Result:User alice may run the following commands on wonderland:
    (rabbit) /usr/bin/python3.6 /home/alice/walrus_and_the_carpenter.py
sudo -l output

The script imports the random module. Since Python checks the current working directory for modules before system paths, a malicious random.py could be planted to hijack the import (Python library/module hijacking).

bash
cd /home/alice
echo 'import os' > random.py
echo 'os.system("/bin/bash")' >> random.py
sudo -u rabbit /usr/bin/python3.6 /home/alice/walrus_and_the_carpenter.py

This dropped into a shell as rabbit.

Shell as rabbit

5. Privilege Escalation — rabbit → root (Not Completed)

Found a SUID binary owned by root in /home/rabbit/:

-rwsr-sr-x 1 root root 16816 May 25 2020 teaParty

Running ./teaParty prompts for input ("Ask very nicely, and I will give you some tea") and crashes with a Segmentation Fault (core dumped) on certain input — indicating a likely stack-based buffer overflow vulnerability in the SUID binary.

Next steps (not completed — lab session expired before this could be finished):

Analyze the binary with gdb / objdump to identify the vulnerable buffer and its offset
Check binary protections (ASLR, stack canaries, NX) with checksec
Construct an exploit to redirect execution and escalate to root
Flags
Flag	Status
user.txt	Not located
root.txt	Not obtained

Lessons / Notes
Directory enumeration + following thematic clues (page titles, hidden HTML elements) was key to finding credentials.
sudo -l is essential after any foothold — it revealed the path to the next user.
Python module hijacking works when a script run via sudo imports a module resolvable from a writable directory.
SUID binaries with unusual names are prime privilege escalation candidates — always check find / -perm -4000 2>/dev/null after gaining a shell.
Ran out of lab time before completing the buffer overflow exploitation on teaParty — plan to revisit with a fresh session.

6. Mitigation Recommendations
Do not expose sensitive information or credentials in web content.
Apply the principle of least privilege in sudoers and file permissions.
Use absolute paths in scripts and binaries that run with elevated privileges.
Restrict write access to scripts and libraries executed by privileged users.
Use SSH key authentication and disable password login where possible.

7. References
TryHackMe Wonderland: https://tryhackme.com/room/wonderland
GTFOBins: https://gtfobins.github.io/
HackTricks Linux Privilege Escalation: https://book.hacktricks.xyz/linux-hardening/privilege-escalation
