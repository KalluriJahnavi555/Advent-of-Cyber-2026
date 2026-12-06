# Advent of Cyber 2026 | Day 4 — Linux System Reconnaissance

> **From figuring out which machine I was on to reading an old script — a beginner's journey into Linux investigation.**

**Challenge:** TryHackMe — Advent of Cyber 2026, Day 4  
**Date completed:** 6 December 2026  
**Focus:** Linux fundamentals, host enumeration, filesystem navigation, system information, and script inspection  
**Part of:** CyberHire — My 100-day preparation journey towards my first cybersecurity role

---

## 1. Why I started Advent of Cyber

After completing my CompTIA Security+ certification, I realised that knowing cybersecurity concepts and actually applying them are two different things. I wanted to move beyond theory, get comfortable with technical environments, and understand how security investigations work in practice.

I started Advent of Cyber with the warm-up challenge, followed by operating system fundamentals, password security, and phishing. Each challenge is helping me connect something I learned in Security+ with something I can actually see, investigate, or try in a lab.

I am still exploring different cybersecurity domains, including vulnerability management, GRC and technical security. I haven't decided whether red teaming is my long-term direction, and that is okay. For now, my goal is to build strong foundations and discover what genuinely interests me rather than force myself into a particular role.

Day 4 reminded me that before investigating a suspicious system, I should probably know which system I am investigating. Sounds obvious. My first few Linux commands politely disagreed.

## 2. What was the challenge about?

The challenge involved exploring a Linux machine called `ECTO1-WEB`, following clues from an old development note, understanding the machine's operating environment, and examining a shell script associated with a web application.

Instead of jumping straight into exploitation, the challenge focused on understanding the system first:

- Which user account am I operating under?
- Which machine am I on?
- What files can I access?
- How long has the machine been running?
- Which Linux distribution is installed?
- What does an unfamiliar script reveal about the application?

This process is called **system enumeration**: systematically gathering information about an operating environment. Both defenders and authorised penetration testers use this skill, although their objectives may differ.

## 3. Foundation: AttackBox vs. lab machine

One of my initial confusions was why TryHackMe provided two machines. The AttackBox is my cloud-based workspace, while the lab machine represents the system I am investigating. They are separate computers connected within the training environment.

| Component | Purpose | What I observed |
| --- | --- | --- |
| AttackBox | My investigation workstation | A Linux shell running as `root` |
| Lab machine | The system being investigated | `ECTO1-WEB`, with the prompt showing `mcskidy` |
| Network | Enables communication between the machines | Each machine has its own network identity |

Being `root` on my AttackBox does **not** automatically give me root privileges on the lab machine. The user, filesystem, hostname, processes and permissions belong to the particular system on which a command executes.

**My investigation flow:**

1. Identify the environment and network identity.
2. Identify the user, hostname and working directory.
3. List files and gather system information.
4. Follow the clues in the old notes.
5. Inspect the application script and consider its security implications.

## 4. My step-by-step approach

**In short:** I first identified my own investigation environment, moved on to the target machine, collected its hostname and filesystem details, checked its uptime and OS release, and followed the development notes towards the application script. Along the way, I learned how to correct command errors and inspect longer files without running their contents.

### Step 1 — Getting comfortable with my investigation workstation

I first explored the AttackBox to understand where I was working.

```bash
whoami
pwd
ls
cd /
ip a
```

`whoami` returned `root`, and `pwd` initially returned `/root`. This helped me understand that `/root` is the root user's home directory, whereas `/` is the top-level directory of the entire Linux filesystem.

I initially typed `cd/` and later `cd / CTFBuilder`, which gave me errors. Linux expects a space between a command and its arguments, and `cd` normally accepts a single directory path. A directory name is also not necessarily an executable command.

For example, if a directory named `CTFBuilder` exists inside `/root`, I can navigate to it using `cd /root/CTFBuilder` instead of trying to run the directory name itself.

I then used `ip a` to view my network interfaces. My output included the loopback interface, a network interface with the AttackBox's private IPv4 address, and Docker-related interfaces. The important lesson was that a single machine can have more than one network interface and IP address.

**Why this matters:** Before investigating another system, I need to understand the environment from which I am working. Otherwise, I could collect evidence from the wrong machine or misinterpret an IP address.

### Step 2 — Identifying the target environment

Inside the lab machine, I saw a terminal prompt similar to:

```text
mcskidy@ECTO1-WEB:~$
```

I used the following commands to identify my location and environment:

```bash
pwd
hostname
ls
```

| Observation | What it tells me |
| --- | --- |
| `mcskidy` | The username shown in the shell prompt; `whoami` can confirm the effective user |
| `ECTO1-WEB` | The hostname returned by `hostname` |
| `/home/mcskidy` | My current directory, returned by `pwd` |
| `notes.txt` | A visible file returned by `ls` |

The easiest way I remember this is: **person, building, room, and objects inside the room.** The user is the person, the hostname is the building's name, the directory is the room, and the files are the objects inside it.

The `WEB` suffix in the hostname suggested that the machine might host a web application. A naming convention is only a clue, though; it is not proof that a web service is running.

**Why this matters:** Host and user identification help prevent mistakes during incident response, asset discovery and vulnerability investigations.

### Step 3 — Checking how long the system had been running

```bash
uptime -p
uptime
```

My terminal reported an uptime of **398 days, 19 hours and 4 minutes**. The detailed `uptime` output also showed the system time, one recorded logged-in user session, and load averages of `0.00 0.00 0.00`.

| Output | Interpretation |
| --- | --- |
| `398 days, 19:04` | Time elapsed since the reported system boot |
| `1 user` | One recorded logged-in user session, not necessarily the number of accounts on the machine |
| `0.00 0.00 0.00` | Very low reported load averages for the preceding 1, 5 and 15 minutes |

An uptime of over a year was interesting because it raised questions about patching, maintenance and whether the machine was still actively managed. However, **high uptime alone does not prove that a system is unpatched, abandoned, vulnerable or compromised.** That would require additional evidence, such as patch records, package versions or vulnerability assessment results.

I also tried `downtime` out of curiosity. My terminal returned `Command not found`. Apparently, Linux was not interested in completing my uptime/downtime vocabulary exercise.

**Why this matters:** Security investigations depend on interpreting evidence correctly rather than treating every unusual observation as a confirmed vulnerability.

### Step 4 — Following the old development notes

After listing the files, the logical next question was what was inside `notes.txt`. The room demonstrated:

```bash
cat notes.txt
```

`cat` stands for concatenate. With a single filename, it displays the file's contents directly in the terminal without editing the file.

The development notes contained dated entries from November 2025. They referred to an unfinished project, proposed names and difficulties with branching logic, including a possible use of regular expressions (regex).

This helped me understand how even ordinary text files can provide valuable context in an investigation. Notes, documentation, configurations and logs can help reconstruct a timeline or point towards another part of the system.

**Why this matters:** A useful investigation does not stop at finding a filename. The contents may contain clues about application behaviour, overlooked security practices or the next artifact that needs inspection.

### Step 5 — Identifying the operating system

```bash
lsb_release -a
```

After initially mistyping the command, I corrected it and retrieved the Linux distribution information.

| Field | Observed value |
| --- | --- |
| Distribution | Ubuntu |
| Description | Ubuntu 24.04.4 LTS |
| Release | 24.04 |
| Codename | noble |

The message about no LSB modules being available did not prevent the distribution information from being displayed.

Linux is the kernel, while Ubuntu is a Linux distribution — an operating system assembled around the kernel with additional software and tools. Identifying the distribution and release helps an analyst understand how the system is maintained and investigate relevant security updates.

Another way to inspect distribution information is `cat /etc/os-release`. I can use `uname -r` to obtain the running kernel version, which is different from the distribution release.

**Why this matters:** In vulnerability management, an accurate OS and software inventory is essential before checking whether particular advisories or vulnerabilities apply. A version number by itself is not a complete patch assessment.

### Step 6 — Exploring an application script

The later stage of the room showed an application directory under `/var/www/ecto1` and a shell script named `call-ecto1.sh`.

```bash
# Script inspection demonstrated in the room
cat call-ecto1.sh | less
```

The pipe operator (`|`) passes the standard output of the first command to the standard input of the second command. Here, `cat` reads the script and `less` lets me scroll through the resulting text.

For a single file, I could also use the simpler equivalent for viewing it:

```bash
less call-ecto1.sh
```

Press `q` to exit `less` and return to the shell prompt — something I had to learn during this exercise too.

The visible script header declared Bash as its interpreter (`#!/bin/bash`) and described a dual CLI/CGI script. It referenced a quotes file and included a URL-decoding function. The room's narrative explained that the application relied on keyword pattern matching, rather than genuine AI, and raised a concern about secrets stored in scripts.

This introduced me to the connection between the operating system and a web application. CGI (Common Gateway Interface) can allow a web server to invoke an external program or script and return its output to a client. A shell script can therefore be part of an application's backend behaviour, not just something an administrator runs manually.

**Why this matters:** Reading unfamiliar code is different from executing it. Inspecting application scripts can reveal unsafe input processing, insecure secret storage and file access patterns worth investigating. I did not test exploitation or establish that a specific vulnerability was present.

## 5. Connecting the dots: from Linux commands to investigation

| Question I am trying to answer | Command or method | Security purpose |
| --- | --- | --- |
| Which user am I? | `whoami` | Identity and privilege context |
| Which machine is this? | `hostname` | Asset identification |
| Where am I? | `pwd` | Filesystem context |
| What files are visible? | `ls` | Artifact discovery |
| What is my network address? | `ip a` | Network interface identification |
| How long has the system been running? | `uptime -p` | Operational and maintenance context |
| What OS distribution is installed? | `lsb_release -a` | Asset inventory and vulnerability research |
| What is inside a file? | `cat` | Evidence and configuration inspection |
| How can I view a long script? | `less` or `cat file \| less` | Controlled text inspection |

The commands themselves are not complicated. The real skill is knowing **which question to ask next, why it matters, and what the output actually proves.**

## 6. Potential attack opportunities vs. defensive controls

This lab was primarily an enumeration and inspection exercise. The following table connects its observations with realistic security risks and defensive measures. It is not a list of vulnerabilities I confirmed or exploits I performed.

| Observation or potential attack opportunity | Possible security impact | Defensive controls |
| --- | --- | --- |
| Hostname, OS and network details collected during reconnaissance | An attacker could use asset information to identify relevant attack paths | Maintain asset inventories, minimise unnecessary exposure, use network segmentation and monitor suspicious discovery activity |
| An unusually long-running server | Potentially missed maintenance or lifecycle gaps, if corroborated | Maintain patch-management records, verify installed updates, use vulnerability scanning and controlled reboot planning where required |
| Development notes accessible to unintended users | Internal architecture, project history or sensitive information could be exposed | Least privilege, appropriate file ownership and permissions, secure documentation storage |
| Secrets embedded in scripts, if present | Credential theft and unauthorised access if exposed | Centralised secrets management, access restrictions, secret scanning and rotation of exposed credentials |
| User-controlled input handled by a CGI or shell script | Injection or unintended behaviour if input is passed unsafely to command execution | Secure coding, strict input validation, safe argument handling and restricted service privileges |
| Incorrect or unexpected file permissions | Unauthorised reading, writing or execution | File permission reviews, least privilege and integrity monitoring |

Not every observable detail is a vulnerability. A functioning security control should be verified with evidence before concluding that it has failed.

## 7. How this connects to CompTIA Security+ (SY0-701)

| Security+ concept | Connection to the Day 4 exercise |
| --- | --- |
| Identity and access management (IAM) | Distinguishing the current user, root privileges and access boundaries between machines |
| Least privilege | Understanding why users and application processes should only have the permissions they require |
| Asset management | Identifying hosts, operating systems and network interfaces |
| Vulnerability management | Gathering reliable system details before determining which vulnerabilities might apply |
| Secure configuration and hardening | Considering services, file permissions and how scripts or sensitive information are stored |
| Incident response | Establishing system context and examining artifacts before making conclusions |
| Application security | Understanding why input validation and secure secrets handling matter in backend scripts |
| Confidentiality, integrity and availability | Restricting sensitive file access, protecting scripts from unauthorised changes and maintaining reliable services |

Security+ gave me the language to describe these concepts. This exercise helped me see what they can look like on an actual system.

## 8. Connecting this to my SAP BW experience

In my current role as a Lead Business Intelligence Analyst working in SAP BW production support, I regularly investigate technical issues by gathering information before making changes. Although the systems and tools are different, the underlying investigative approach is familiar.

| My SAP BW production support experience | Equivalent mindset in cybersecurity |
| --- | --- |
| Confirm the SAP system and environment before troubleshooting | Identify the correct host and user context before investigating |
| Inspect process chains, DTP failures and job logs | Examine files, scripts, system information and logs for evidence |
| Review authorisation-related issues and coordinate access requests | Apply identity management and least-privilege principles |
| Investigate source-to-target data flow and dependencies | Understand how a web application, scripts, files and host interact |
| Check Redwood scheduling and operational status | Consider system availability, uptime and operational history |
| Document observations, coordinate fixes and verify resolution | Practise evidence-based investigation, remediation tracking and reporting |

This helped me recognise that I am not starting cybersecurity entirely from scratch. My existing experience in production support, troubleshooting, documentation and cross-team coordination is transferable. Linux simply gives me a new environment in which to apply those skills.

## 9. My mission debrief — what went wrong and what I learned

TryHackMe's automated feedback highlighted command-entry errors, specifically `downtime` and `lab_release`, and the correction of the mistyped command. Earlier in the session, I also struggled with directory navigation.

While some of these were genuine mistakes, `downtime` was an intentional experiment. The distinction matters: curiosity is valuable, but accurate command entry is also important when investigation time is limited.

My improvement plan:

- Use `Tab` for command or filename completion where supported.
- Use the up arrow to retrieve and correct previous commands instead of retyping everything.
- Understand what a command does before executing it.
- Use `man` or `--help` when I need to understand a command's options.
- Focus on accuracy and evidence first; speed will come with practice.

A few terminal errors were a small price to pay for understanding how Linux actually works. Better here than during a production incident!

## 10. Key takeaways

- The AttackBox and target machine have separate identities and permissions.
- Linux commands are tools for answering investigative questions, not just things to memorise.
- System information provides context; it does not automatically prove a security issue.
- Notes and scripts can reveal application behaviour and historical clues.
- Accurate asset identification and evidence interpretation are foundational skills for vulnerability management, GRC and incident response.

Day 4 was a reminder that cybersecurity is not always about finding a complicated exploit. Sometimes, it starts with knowing who you are, where you are, what you can see, and asking the right next question.

**One command at a time. One connection at a time.**

---

*This write-up documents an authorised TryHackMe training exercise and my personal learning. It distinguishes observed terminal outputs from concepts demonstrated in the room. Challenge answers, flags, credentials and live lab IP addresses have been omitted.*
