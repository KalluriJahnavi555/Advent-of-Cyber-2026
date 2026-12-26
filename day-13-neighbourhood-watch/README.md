# Day 13 · Neighbourhood Watch
**Why I’d close one alert and escalate the other**

TryHackMe · Advent of Cyber 2026 · Kalluri Jahnavi

At 08:05, someone accessed a generator controller. At 08:13, a firewall allowed three connections. If I had to pick the more worrying line from those two descriptions alone, I’d probably pick the generator. The other one literally says *Allowed*.

And that’s how I nearly gave a firewall the final say in a security investigation. 😅

Wareville has lost power. McSkidy’s Security Operations Centre (SOC) is still online thanks to its backup generator. The bank, hospital and school have stopped reporting. My job in this browser-based exercise is to work through the records in Wareville Watch. I want to understand which activity fits the town’s normal routine and which deserves another analyst’s attention.

[First record](#1-reading-my-first-record) · [SIEM](#2-how-the-records-reach-the-soc) · [Generator](#3-the-generator-alert) · [Grid timeline](#4-investigating-the-blackout) · [Handover](#5-my-shift-handover) · [Interview practice](#interview-practice)

## 1. Reading my first record

I started by turning a row of data into a sentence. At 08:02, a school laptop connected to the school website and the firewall let the connection through.

| Field | Value in Wareville Watch | The question it answers |
|---|---|---|
| Time | 08:02 | When did it happen? This helps me line it up with records from other systems. |
| Source | `SCHOOL-LAPTOP-03` | Which device started the connection? This identifies a device. I still don’t know who was using it. |
| Destination | `school.wareville.local` | Where was it going? A school laptop visiting the school site fits the activity I’d expect. |
| Action | Allowed | What did the firewall decide? Its rules permitted the connection. A blocked connection would have been stopped at that point. |

Think of a security guard letting a delivery van through the gate. The gate register can tell me when the van entered. To find out whether anyone ordered a delivery, I’d check a different record. That’s exactly the distinction I needed later.

## 2. How the records reach the SOC

A **SOC** is the team and operation responsible for monitoring security activity, investigating concerns and coordinating a response. A **SIEM**, short for Security Information and Event Management, is one tool the team uses to bring records together and flag activity for review.

![Host and network logs reach the SIEM, which organises the records and checks detection rules before an analyst reviews an alert.](assets/collection.png)

### Two views of the same activity

| Log source | What it can show | What I’d still need to check |
|---|---|---|
| Host · laptop or server | A sign-in on a laptop or a file opened on a bank server | Which network connections happened around that time? |
| Network · firewall | Which endpoints communicated and whether the connection was permitted | Which application on the device started it? |
| Network · DNS server | Which name a device looked up and, if logged, the address returned | Did a connection actually follow? A lookup alone can’t tell me that. |

**DNS** stands for Domain Name System. It helps a device find the network address behind a name. That matters when one record shows a name and another shows only an IP address.

| Stage | What happens in plain English | Why it helps |
|---|---|---|
| Forwarding | A collector or small program sends records from a device to the central system. | The analyst can compare activity across town from one desk. |
| Ingestion | The SIEM receives the records. | Missing input can leave gaps in the story. |
| Normalisation | It organises different formats into comparable fields such as time and source. | I can put a firewall record beside a laptop record and follow the sequence. |
| Correlation | It links related activity using details such as a device name and time. | A sign-in and a connection on the same controller become easier to examine together. |
| Detection | A rule checks for a condition worth reviewing, such as a missing heartbeat. | The analyst gets a focused question to investigate. |

### Four words I used to mix up

| Term | Everyday example | Wareville example |
|---|---|---|
| Event | A person opens an office door. | The generator controller is accessed. |
| Log | The entry register stores the time and badge ID. | A record stores the access time, source and destination. |
| Alert | A system tells security the door opened outside normal hours. | A rule flags access to the generator controller. |
| Incident | A guard verifies that someone entered without permission. | A confirmed security problem would call for a response. The grid records alone leave the cause open. |

A single event can raise an alert. Several related events can also produce one alert. Either way, I still need to check the context. That first assessment is called **triage**.

## 3. The generator alert

The title said *Generator controller accessed*. The most useful piece of evidence was sitting in a maintenance schedule.

| What I checked | What the lesson showed | How it affected my decision |
|---|---|---|
| Time | 08:05 | The daily generator status check was scheduled for exactly this time. |
| Source | `MCSKIDY-SOC` | The request came from the expected system for the check. |
| Destination | `HOUSE-GENERATOR` | The check reached the intended controller. |
| Decision | **Expected activity** | Close the alert and record the matching schedule, source and destination. |

If the time matched but the request came from a school laptop, I’d have another question. Anyone can turn up at 08:05. I’d still want to know why *that laptop* was checking the generator.

**My closure note**

> The 08:05 access from MCSKIDY-SOC to HOUSE-GENERATOR matches the scheduled daily status check. Closing as expected activity.

The rule picked up a real access event. Calling it a faulty detection would miss the point. The maintenance schedule explained why that access was reasonable.

## 4. Investigating the blackout

At 08:15, Wareville Watch raised **Grid controller heartbeat lost** for `GRID-TRAIN-01`.

A heartbeat is a device’s regular “I’m here” message. If a friend usually texts me after reaching home and today the text doesn’t arrive, I’ll check on her. I can’t tell from the missing message whether her phone died, the network failed or something happened on the way.

That’s why I went back a few minutes in the timeline.

![Five points in time from the approved 08:11 update through the 08:15 alert. The repeated connections and missing heartbeat are highlighted.](assets/timeline.png)

| Time | Source → destination | Recorded activity | My interpretation |
|---|---|---|---|
| 08:11 | `GRID-TRAIN-01` → `updates.wareville.local` | Allowed update traffic | The update service is on the approved list. This fits the controller’s job. |
| 08:12 | `TBFC-LAPTOP-07` → `GRID-TRAIN-01` | Test account sign-in | Useful context. I’d check for planned testing and who was assigned to it. The account name alone can’t identify the person. |
| **08:13** | `GRID-TRAIN-01` → `10.10.24.19` | **Three allowed connections** | The supplied records don’t tie this address to an approved destination. This is the first entry I’d pin. |
| **08:14** | `GRID-TRAIN-01` → `soc.wareville.local` | **Heartbeat stopped** | The controller stopped reporting one minute later. This is the second entry I’d pin. |
| 08:15 | Wareville Watch monitoring | Heartbeat alert raised | The alert appeared a minute after the last change. The alert time and the event time answer different questions. |

### How can a connection be allowed and unapproved?

| Question | Where I look | Answer in this case |
|---|---|---|
| Did the firewall permit it? | The recorded action | Yes, three connections went through. |
| Was the destination expected for this particular controller? | Its approved destination list | Only `updates.wareville.local` and `soc.wareville.local` were listed. |
| Could the address belong to one of those names? | DNS records from that time or an asset inventory | It could. The supplied timeline gives no mapping, so the exercise treats the address as unapproved. |
| Does the address itself prove malicious activity? | Supporting evidence about the device and traffic | No. The reason to investigate is the unexplained contact followed closely by a loss of monitoring. |

The detail that made me pause was the one-minute gap. It tells me **where to look next**. It doesn’t tell me what caused the blackout.

![The scheduled generator check can be closed. The grid controller evidence calls for escalation while the cause remains open.](assets/decision.png)

| Possible decision | What I would be saying | Does the evidence support it? |
|---|---|---|
| Close the alert | I can explain the activity as routine. | No. I still can’t account for the repeated connections and the missing heartbeat. |
| Declare a confirmed attack | I have evidence of a malicious act. | No. Timing alone doesn’t establish malicious intent or cause. |
| **Escalate for investigation** | I have a specific concern that warrants deeper review. | Yes. I can point to two records, explain their significance and ask focused follow-up questions. |

## 5. My shift handover

I know from production support how frustrating it is to receive “Please check, issue occurred” at the beginning of a shift. I’d rather give the next analyst a starting point.

> **Asset** — GRID-TRAIN-01  
> **Observation** — At 08:13 the controller made three allowed connections to 10.10.24.19. The supplied records do not associate the address with either approved destination. The heartbeat stopped at 08:14. Wareville Watch raised the alert at 08:15.  
> **Decision** — Escalate for investigation. The cause of the heartbeat loss and any connection to the wider blackout remain unconfirmed.  
> **Next check** — Verify the destination against historical DNS and asset records. Review the 08:12 test sign-in alongside the maintenance schedule.

### What I’d ask the next analyst to verify

These are follow-up checks I’d suggest. The exercise screenshots don’t show the results.

| Open question | Evidence to review | What it might clarify |
|---|---|---|
| Was testing scheduled? | Maintenance ticket, account assignment and sign-in logs | Whether the test account was used as expected. |
| What was at that address? | DNS responses and asset inventory at 08:13 | Whether the controller reached a known service under a different identifier. |
| What did the connections carry? | Available network records and application logs | Which service was involved. A connection count alone can’t establish what data moved. |
| Why did the heartbeat disappear? | Device health, power, network and monitoring records | Whether the controller stopped, the path failed or monitoring stopped receiving messages. |
| Was the issue wider than one controller? | Heartbeat histories from nearby assets | Whether several devices went quiet together, which could point to a shared dependency. |

The room describes a final case screen after the handover. My screenshots end at the question asking for the flag, so I’m documenting the decision and the handover I’d submit. I haven’t verified a completion flag.

## How this connects to my SAP BW work

Imagine a dashboard hasn’t refreshed by 08:15. The first question I’d ask is when the last successful load finished. Then I’d look at the process chain, the source and the job schedule. A reporting delay can have several explanations, just like a missing heartbeat.

| In SAP BW production support | In this SOC exercise | Habit I can carry across |
|---|---|---|
| A job runs outside its usual window. | A sensitive controller is accessed. | Check the approved change or maintenance window before escalating. |
| I compare scheduler history with process chain logs. | I compare sign-in, firewall and monitoring records. | Build one timeline and check whether the timestamps line up. |
| A load shows green but the expected figures are missing. | A connection shows Allowed but the destination is unexpected. | Ask exactly what the status field guarantees. |
| I hand over an unresolved reporting issue. | I escalate a lead about the grid controller. | Name the affected system, the last known good activity and the next check. |

## Interview practice

| Security+ concept | How I’d explain it using Day 13 |
|---|---|
| Security monitoring | A SIEM helps bring together evidence from different systems. The analyst checks it against normal behaviour and approved activity. |
| Detection and analysis | A rule raised the heartbeat alert. Reviewing earlier records helped me decide why it deserved escalation. |
| Availability | Losing the heartbeat affects my visibility into the controller. I still need a separate check to establish whether the service itself is down. |
| Confidentiality and integrity | I’d need evidence of unauthorised disclosure or changes before claiming that data was exposed or altered. |
| Incident communication | I’d separate observations, working theories and next actions so the next person knows what’s verified. |

**How would you triage an alert?**

> I’d identify the affected asset and check what triggered the alert. Then I’d compare the activity with the schedule and approved destinations and review the surrounding logs. In the Wareville exercise, that explained the generator access. The grid controller still had three unexplained connections just before it stopped reporting, so I’d escalate those two observations and document what remained unknown.

The most useful question I’m taking away from this room is **“What does this field actually tell me?”** I’ll probably hear it in my head the next time I see a perfectly green job in SAP BW and somebody asks why their report is empty.

---

*Learning source — TryHackMe, Advent of Cyber 2026, Day 13, Neighbourhood Watch, Tasks 1–5. The times, devices and activity come from the Wareville Watch lesson screenshots. I’ve illustrated the case in my own words. The comparisons, sample notes and follow-up questions are my learning reflections.*
