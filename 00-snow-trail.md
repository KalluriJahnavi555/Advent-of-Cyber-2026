# Advent of Cyber 2026 — Warm-up: Snow Trail

> A beginner's learning journal connecting CompTIA Security+ theory with a simulated cybersecurity investigation.

**Platform:** TryHackMe  
**Level:** Beginner  
**Concepts explored:** Digital Forensics, Network Log Analysis, Linux Fundamentals, Social Engineering, IoT Security, Embedded Systems and Incident Containment.

> **Spoiler notice:** This post discusses the challenge's investigation steps and story twists, but omits exact clue values and flags.

---

## Table of contents

- [The challenge](#the-challenge--snow-trail)
- [Before the investigation](#before-the-investigation--something-looked-suspicious)
- [Task 1 — Surveillance footage](#task-1--repairing-surveillance-footage)
- [Task 2 — Network logs](#task-2--investigating-network-logs)
- [Task 3 — Browser profile](#task-3--recovering-a-browser-profile)
- [Task 4 — Image recovery](#task-4--restoring-a-corrupted-image)
- [Task 5 — The phishing trap](#task-5--and-then-the-investigator-became-the-target)
- [Incident containment](#the-final-task--containing-the-threat)
- [Connecting everything together](#connecting-everything-together)
- [What I learned](#what-i-learned)
- [My reflection](#my-reflection)

---

## The challenge — Snow Trail

The story begins in a fictional town called Wareville. The streets are empty, the offices are deserted, and a security breach has occurred at The Best Festival Company (TBFC).

A digital assistant helps me investigate the breach by providing different pieces of evidence. My responsibility is to choose the appropriate computing devices, process the evidence and uncover five clues about the hacker.

The clues I was looking for were:

- Attack start time
- IP address
- Hacker's alias
- Geolocation
- Machine serial number

What initially appeared to be a simple device-selection exercise gradually became a lesson in digital forensics, networking, social engineering and incident response.

---

## Before the investigation — Something looked suspicious

One of the first emails I encountered was supposedly from the organisation's People & Culture department.

It offered employees an entire month of paid holidays, a sponsored vacation and a festive bonus. All they had to do was claim the offer before midnight using their usual work credentials.

A whole month of paid holidays with no work? Tempting enough to make anyone briefly forget their cybersecurity training.

But several details caught my attention.

| Email content               | Social engineering technique    |
| --------------------------- | ------------------------------- |
| Fully paid vacation         | Enticement                      |
| Claim before midnight       | Urgency                         |
| Limited availability        | Scarcity                        |
| People & Culture department | Authority                       |
| Keep the offer confidential | Isolation                       |
| Use your work credentials   | Potential credential harvesting |

This immediately reminded me of the social engineering concepts I had studied in Security+.

The email appeared suspicious, although there was not enough evidence to confirm that it was the initial cause of the breach.

What I found interesting was how the email potentially manipulated human emotions before attempting to compromise technology.

---

## Task 1 — Repairing surveillance footage

**Objective:** Identify when the breach occurred.  
**Device used:** Workstation.

The first task involved repairing a large, corrupted surveillance video. The challenge mentioned that the file required significant processing power, which made the workstation the most appropriate device based on the available choices.

I transferred the footage to the workstation, processed it, examined the restored video and recovered the timestamp.

The steps I followed were:

1. Read and understand the evidence requirement.
2. Identify the appropriate computing device.
3. Transfer the surveillance footage.
4. Repair and inspect the video.
5. Add the recovered timestamp to the case file.

### Why does the timestamp matter?

Knowing when suspicious activity occurred gives investigators a starting point. Instead of searching through thousands of unrelated events, they can narrow their investigation to a relevant time window.

This is the beginning of reconstructing an incident timeline.

> **Security+ connection:** Digital forensics, evidence recovery, incident investigation and evidence integrity.

---

## Task 2 — Investigating network logs

**Objective:** Identify the IP address associated with the suspicious activity.  
**Device used:** Server.

This was probably the task that made me question the most things.

Using the timestamp recovered from the previous task, I had to search the office's network logs.

Initially, I tried executing the command on the workstation. The command returned an error indicating that the required file did not exist.

The investigation involved three Linux commands:

```bash
systemctl status network-log
```

Checks the status of the network logging service.

```bash
journalctl -u network-log --since today
```

Retrieves matching journal entries for the specified service.

```bash
grep "HH:MM" /var/log/network.log
```

Searches the network log file for a particular time. Here, `HH:MM` represents the timestamp recovered during the investigation.

The problem wasn't the syntax of the search command. I was simply executing it on the wrong machine.

After locating the office server, I ran the search again and successfully recovered the IP address identified by the lab.

### But why were the network logs on a server?

This was where my curiosity took over.

Why not a router? Doesn't a router handle network traffic? And if organisations have SIEM tools, why are we manually searching a server?

I eventually understood that three different activities were involved:

- Generating logs
- Collecting and storing logs
- Analysing logs

Routers, firewalls, servers and other systems can generate logs. Those records can then be forwarded to a central logging server or directly to a SIEM for analysis.

```text
Routers / Firewalls / Servers
              |
        Log forwarding
              |
    Central logging infrastructure
              |
             SIEM
              |
       Security analyst
```

This is an illustrative enterprise architecture. In the lab, the required network records were stored on the office server.

Coming from an SAP BW background, I found this surprisingly relatable. We extract data from different source systems, centralise it and analyse it to obtain meaningful business insights. Security monitoring follows a somewhat similar principle, except that the information being analysed consists of security events.

I also noticed inconsistencies between the displayed network log timestamps and the recovered video timestamp. Although the simulation returned the expected clue, a real investigation would require further validation.

That taught me another important lesson: a tool returning a result does not automatically make the result reliable.

> **Security+ connection:** Network monitoring, public and private IP addresses, SIEM, Syslog, event correlation and investigative data sources.

---

## Task 3 — Recovering a browser profile

**Objective:** Discover the hacker's alias.  
**Device used:** Laptop.

The next task involved a damaged computer located in a meeting room. Since the computer could not be moved, I needed a portable device that could operate on its own battery.

I carried a laptop to the damaged computer and connected it. The recovery application detected a damaged 512 GB SSD.

I proceeded with the recovery process to retrieve the browser profile evidence and obtain the alias.

### Why investigate a browser profile?

A browser does more than display websites. Depending on its configuration and usage, it can retain digital traces such as browsing history, cookies, cached files, download records, autofill data and profile information.

These traces are known as digital artifacts.

Another interesting takeaway was that a damaged computer does not necessarily mean all its data has been destroyed. An SSD uses non-volatile storage, meaning that stored information can remain even when the computer loses power.

Of course, real-world forensic recovery involves more precautions than simply pressing a Recover button.

Investigators may need to preserve the original storage device, acquire a forensic copy, verify its integrity using hashes and maintain a chain of custody.

> **Security+ connection:** Digital forensics, volatile and non-volatile evidence, hashing, evidence acquisition and chain of custody.

---

## Task 4 — Restoring a corrupted image

**Objective:** Identify the geographical location associated with the evidence.  
**Device used:** Desktop.

I received a scrambled image that needed to be reconstructed.

Initially, I transferred it to the server. After reviewing the device descriptions, I realised that the desktop was specifically intended for rebuilding and viewing recovered image files in this challenge.

I transferred the image to the desktop and used the Image Rebuilder application.

The application examined the file signature, file structure and data blocks before completing the image recovery.

The restored image revealed a map containing the required geographical clue.

### What else can an image reveal?

This task introduced me to an interesting area of investigation: image forensics and geolocation.

An image can potentially reveal more than what is visible to our eyes.

For example, photographs may contain EXIF metadata that includes camera information, capture timestamps and GPS coordinates.

Investigators can also use visible landmarks, road signs, buildings and geographical features to identify locations through OSINT (Open Source Intelligence).

In this particular challenge, the location was revealed visually through the restored image.

> **Security+ connection:** Digital evidence, information disclosure, metadata, reconnaissance and evidence integrity.

---

## Task 5 — And then the investigator became the target

**Apparent objective:** Recover the hacker's machine serial number.  
**Device used:** Mobile phone.

The fifth email instructed me to scan a QR code attached to the case file.

After successfully following four instructions from the digital assistant, I naturally continued following the fifth one.

I opened the camera, aligned the QR code and repeatedly tried scanning it.

At this point, I was more concerned about why the camera wasn't scanning than whether I should be scanning the code in the first place.

And that was the actual lesson.

The fifth email had been sent by the hacker impersonating the digital assistant. The sender's address contained a subtle character substitution, replacing letters with visually similar numbers.

I had been so focused on investigating the hacker that I momentarily forgot that the hacker could also target me.

This is what made the challenge particularly meaningful to me. Social engineering isn't necessarily about creating an entirely new relationship of trust. Sometimes, it is about exploiting the trust that already exists.

The legitimate assistant then informed me that the hacker had taken control of multiple devices and could still reach systems connected to the office network.

The fifth clue was no longer my immediate priority.

> **Security+ connection:** Phishing, impersonation, QR code phishing (quishing), social engineering and trust exploitation.

---

## The final task — Containing the threat

My responsibility now shifted from investigating the incident to restricting the attacker's access.

I had to identify and disconnect three IoT (Internet of Things) devices:

- Smart speaker
- Smart thermostat
- Network printer

I also tried disconnecting the coffee machine, only to discover that it was not connected to the network.

Apparently, the coffee machine was just peacefully doing its job while I was treating it like a national security threat.

This helped me understand the difference between a standalone embedded system and a network-connected IoT device.

An embedded system performs a dedicated function. An IoT device has connectivity that allows it to communicate with other devices or services. Many IoT devices are themselves embedded systems.

By disconnecting the three network-connected devices, I completed the containment task.

### Why containment and not eradication?

Disconnecting a compromised device restricts its network communication, but it does not necessarily remove malware or fix the vulnerability that allowed the compromise.

That is the distinction between containment, eradication and recovery.

> **Security+ connection:** Incident response, IoT security, embedded systems, network isolation, attack surface reduction and lateral movement.

---

## Connecting everything together

```text
Suspicious holiday email + reported security breach
          |
    Evidence collection
          |
  +----------------------+
  | Surveillance footage |
  | Network logs         |
  | Browser profile      |
  | Recovered image      |
  +----------------------+
          |
    Evidence correlation
          |
  Impersonation attempt
          |
   Active threat revealed
          |
   Identify IoT devices
          |
     Network isolation
          |
       Containment
```

The exact initial attack mechanism was not established by the evidence I examined, but the challenge demonstrated how different areas of cybersecurity can come together during an investigation.

---

## What I learned

| Activity                       | Cybersecurity learning               |
| ------------------------------ | ------------------------------------ |
| Repairing surveillance footage | Incident timelines                   |
| Searching network logs         | Linux and network forensics          |
| Recovering a browser profile   | Digital artifacts                    |
| Restoring an image             | Image forensics and geolocation      |
| Receiving a malicious email    | Social engineering and impersonation |
| Disconnecting IoT devices      | Incident containment                 |

---

## My reflection

This was only the warm-up challenge, but it made me revisit several concepts that I had previously understood only through theory.

What I appreciated most was that every piece of evidence led to another question. Why was the information stored there? What generated it? What does it actually prove? Can I trust the result? And can I trust the person asking me to investigate it?

I don't expect to remember every command or technical detail immediately. What I want to develop is the ability to ask better questions, connect information and understand why something works the way it does.

Perhaps learning cybersecurity is less about having all the answers and more about developing the curiosity to investigate what we don't understand.

And with that, my Advent of Cyber journey begins.

---

*Platform: TryHackMe — Advent of Cyber 2026*

*Challenge: Snow Trail — Warm-up*

*This write-up documents my personal learning experience in a simulated, authorised cybersecurity environment. Exact evidence values and flags have been intentionally omitted.*
