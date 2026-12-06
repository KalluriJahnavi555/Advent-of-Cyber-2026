# Advent of Cyber 2026 | Day 03 — Gone Phishing

> What if an attacker didn't have to break into a system at all? What if convincing someone to open the door was enough?

**Platform:** TryHackMe  
**Challenge:** Day 3 — Gone Phishing  
**Focus:** Phishing analysis, social engineering, human psychology and defensive security

## Why I Started Exploring the Red Team Side of Cybersecurity

After studying for CompTIA Security+, I wanted to move beyond definitions and understand how the concepts I had learned actually play out in real situations. I started exploring the Red Team side of cybersecurity because I was curious about how attackers think, identify weaknesses and take advantage of them.

I am still figuring out which area of cybersecurity interests me the most. I don't necessarily know whether Red Teaming is where I want to end up, but understanding the attacker's perspective seems like a good place to start. After all, how can I understand what needs to be defended if I don't understand what someone might try to exploit?

I began my Advent of Cyber journey with the warm-up challenge. In this write-up, however, I am focusing specifically on Day 3 and what it taught me about phishing from both the attacker and defender perspectives.

## 1. What Was the Challenge?

The challenge takes place in a fictional town called Wareville. McSkidy, who runs the town's security operations centre (SOC), wakes up to discover that almost everyone has left town while malicious traffic is hitting its systems.

The reason? An email promising every resident a fully paid December holiday, apparently from their employer. Everyone believed it except McSkidy.

No sophisticated exploit was needed to persuade the residents to leave. The attacker simply understood what people would want to believe. I mean, an entire month of paid leave? Even my curiosity would probably need its own security control.

My task was to understand why the email worked, identify the warning signs of phishing and investigate 11 simulated emails in Wareville's inbox to distinguish legitimate communication from phishing attempts.

## 2. Understanding Why Phishing Works

Phishing is a form of **social engineering** in which deceptive electronic messages persuade people to perform actions such as clicking malicious links, disclosing credentials or approving fraudulent payments.

What interested me was the psychology behind it. An attacker doesn't always need to exploit a technical vulnerability first. Sometimes, the initial opportunity is a person's trust, fear, excitement or sense of responsibility.

The room highlighted three persuasion techniques:

| Persuasion technique | What it exploits | Example |
| --- | --- | --- |
| Authority | Trust in someone with power or responsibility | A message claiming to be from HR or IT support |
| Reward | Desire to receive something valuable | A free holiday, discount or job opportunity |
| Urgency | Pressure to act before verifying | Confirm before the offer expires |

These techniques often work together. A message can look familiar, offer something attractive and create a deadline, leaving the recipient less inclined to verify it.

The room also made an important point about artificial intelligence: polished grammar and personalized greetings are no longer reliable indicators of authenticity. Attackers can use AI to produce convincing messages at scale.

## 3. How I Approached the Investigation

Before opening the simulated inbox, I learned five warning signs and used them to guide my analysis.

| Check | What I looked for | Why it matters |
| --- | --- | --- |
| Display name vs. sender address | The full email address rather than just the visible name | A friendly display name can be misleading |
| Domain | Misspellings, extra words or unfamiliar domains | An attacker can impersonate an organization using a similar-looking domain |
| Hyperlink | The destination revealed by hovering | A button's visible text does not tell me where it leads |
| Urgency and pressure | Deadlines, threats and unusually attractive offers | These can encourage decisions without verification |
| Greeting | Whether it fits the recipient and the context | A generic greeting may indicate mass targeting, but is not proof of phishing |

### Understanding hovering

Hovering means moving the mouse pointer over a link without clicking it. In the lab, this revealed the underlying destination of buttons such as **Review Invoice** and **Confirm My Holiday**.

For example, a button saying **Confirm My Holiday** revealed this simulated destination:

```text
hxxps://tbfc-holiday-2026[.]thm/confirm
```

The expected organizational domain was `wareville.thm`, not `tbfc-holiday-2026.thm`.

The two URLs might look relevant to the same organization, but the domains are different. A separate domain requires independent verification; a familiar word in a domain is not proof of ownership.

I also learned that HTTPS is not a certificate of honesty. It protects communication with the destination under normal TLS validation, but a phishing website can use HTTPS too.

## 4. The Practical Challenge — Investigating the Wareville Inbox

I opened Task 4, **The Verdict**, through the View Site button and worked through the inbox one email at a time. For each message, I considered the sender, context, destination and the action the email was requesting. Where I inspected a link, I hovered rather than following it.

The exercise gave immediate feedback after a verdict, which helped me understand the difference between noticing something suspicious and identifying meaningful evidence.

| No. | Email scenario | Verdict | Main evidence or reasoning |
| --- | --- | --- | --- |
| 1 | Invoice follow-up | Phishing | Familiar-looking reply thread, professional pressure and an invoice link; the lab confirmed phishing |
| 2 | Meeting rescheduling | Legitimate | Routine scheduling request, no links or attachments, and a genuine colleague address confirmed by lab feedback |
| 3 | Free World Cup fan bundle | Phishing | Generic greeting, deadline and unrelated `fanbundle-rewards[.]info` destination |
| 4 | Helpdesk account suspension | Phishing | Generic greeting, fear of account suspension and unrelated `tbfc-helpdesk-support[.]thm` destination confirmed by feedback |
| 5 | Cloud storage upgrade | Phishing | Generic greeting, discounted upgrade and limited-time offer |
| 6 | Cloud subscription renewal | Phishing | Unusual activity warning combined with an 80% discount, pressure to renew and fear of losing files |
| 7 | Package delivery | Phishing | Unrelated `parcel-post-updates[.]info` tracking destination |
| 8 | Monthly company update | Legitimate | Routine newsletter and link pointing to `wareville[.]thm` |
| 9 | Office supplies delivery | Legitimate | Routine internal delivery notification with no unusual pressure |
| 10 | Google AI job opportunity | Phishing | Attractive unsolicited opportunity, limited interview slots and suspicious `zoom-webinars[.]us` destination |
| 11 | Fully paid December holiday | Phishing | Authority, reward, urgency and unrelated `tbfc-holiday-2026[.]thm` destination |

*The table records the investigation verdicts and the evidence available in my notes. I did not capture the expanded sender addresses or link destinations for every message. The final flag and completion score are not included.*

### The mistake that taught me the most

I incorrectly classified the fourth email, which appeared to come from the TBFC Helpdesk, as legitimate.

The lab feedback revealed that the verification link led to `tbfc-helpdesk-support[.]thm`, a domain unrelated to the expected organizational domain. The email also used a generic greeting and threatened account suspension.

This was a useful reminder that I should not trust a message simply because it appears to come from IT support. As someone accustomed to responding to production issues, I can see how a familiar operational request might trigger a quick response.

Interestingly, urgent account suspension can also happen during a genuine security incident. The decisive clue here was not urgency alone, but the unrelated destination and the surrounding context.

### The final email brought everything together

The last message was the same holiday offer that started the Wareville story. It was personalized, professionally written and signed by a team claiming to represent Human Resources. It offered a generous reward and asked for confirmation before Friday.

Hovering over **Confirm My Holiday** exposed the unexpected domain. My verdict was phishing: the message combined psychological persuasion with a suspicious technical indicator.

## 5. Connecting Attacks with Defensive Controls

One of the things I wanted to understand was not just how to recognize phishing, but what organizations can do to reduce the chances of it succeeding.

| Attacker's opportunity | Defender's countermeasure |
| --- | --- |
| Misleading display names or impersonated sender identities | Inspect sender details; use impersonation detection and domain authentication |
| Lookalike or unrelated domains | Domain monitoring, reputation checks and independently verified official addresses |
| Masked malicious hyperlinks | Link inspection, URL filtering and secure email gateway protections |
| Urgency, fear, authority or tempting offers | Security awareness training and verification through a trusted second channel |
| Fraudulent invoice or payment requests | Independent payment verification, approval workflows and separation of duties |
| Stolen credentials | Phishing-resistant multi-factor authentication (MFA), such as passkeys or security keys |
| Compromised employee mailboxes | Sign-in monitoring, session revocation, account recovery and investigation of mailbox activity |
| AI-generated convincing messages | Layered technical detection, contextual verification and continuous security awareness |
| Employees falling for malicious emails | Easy phishing reporting, incident response, containment and least-privilege access |

These are additional defensive concepts connected to the lab, not controls I configured during the exercise.

Email authentication mechanisms such as SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail) and DMARC (Domain-based Message Authentication, Reporting and Conformance) can help detect certain kinds of domain spoofing. They do not guarantee that a message is safe: a lookalike domain or a compromised legitimate mailbox can still send malicious email.

## 6. Connecting This Challenge to CompTIA Security+

Studying Security+ introduced me to these concepts individually. This exercise helped me see how they fit together.

| Security+ concept | How it connects to Day 3 |
| --- | --- |
| Social engineering | Manipulating a person into taking an action |
| Phishing | Using deceptive electronic messages to obtain information or induce actions |
| Spear phishing | Targeted phishing tailored to a specific person or group; personalization alone does not prove it is targeted |
| Pretexting | Creating a believable story, such as a pending invoice or account problem |
| Impersonation | Pretending to be HR, IT support, a courier or a recruiter |
| Business Email Compromise (BEC) | Related risk involving fraudulent business communications, such as invoice approval requests |
| Credential harvesting | A possible objective when a malicious link leads to a fake login page |
| Security awareness | Recognizing suspicious messages and knowing how to report them |
| Incident response | Investigating reported messages, determining exposure and containing threats |
| Defense in depth | Combining technical controls, human verification and response procedures |

The lab primarily involved manual phishing identification. I did not conduct credential harvesting, configure an email gateway or perform real incident response. Those are connected concepts that help explain the broader security picture.

## 7. How My SAP BW Experience Helps Me Understand Phishing Analysis

Coming from SAP BW production support, I am familiar with monitoring process chains, investigating failures, handling authorization-related escalations and communicating with different teams when something goes wrong.

At first, phishing analysis might seem unrelated to business intelligence. But the investigative mindset is surprisingly transferable.

| SAP BW production support | Cybersecurity application |
| --- | --- |
| Monitoring process chains for failures | Monitoring security alerts for suspicious activity |
| Checking job logs and source systems | Examining message headers, sender information and link destinations |
| Establishing the cause rather than trusting the first error message | Validating evidence rather than trusting an email's subject or display name |
| Assessing affected data loads and dependent reports | Assessing affected users, accounts and systems |
| Handling authorization escalations | Understanding access controls and the impact of compromised accounts |
| Escalating issues to the appropriate technical team | Reporting suspicious messages to the SOC or incident response team |
| Documenting findings and resolutions | Maintaining investigation records and lessons learned |

For example, imagine receiving an email that claims a critical SAP BW production process chain has failed and asks me to sign in through a provided link to restart it. The message appears operationally relevant, which is exactly why it could be convincing.

Instead of following the link, I would independently open the approved SAP environment, verify the actual process-chain status and contact the responsible team through an established channel. This is an illustrative scenario, not an incident I experienced.

My SAP BW experience does not automatically make me a security analyst, but it gives me a foundation in monitoring, evidence-based troubleshooting, escalation and understanding operational impact. These are skills I can build on while learning cybersecurity-specific tools and techniques.

## 8. How a Phishing Investigation Fits into the Bigger Picture

```mermaid
flowchart TD
    A[Deceptive email arrives] --> B[Email security controls inspect message]
    B -->|Not blocked| C[Recipient receives email]
    C --> D[Inspect sender and destination]
    D --> E[Verify request through a trusted channel]
    E -->|Suspicious| F[Report to security team]
    E -->|Independently verified| G[Proceed through approved channel]
    F --> H[SOC investigates exposure and evidence]
    H --> I[Contain threats and improve defenses]
```

This is a simplified real-world defensive workflow, not a description of tools implemented in the lab. In practice, a security analyst may also inspect email headers, safely analyze URLs and attachments, search for other recipients and determine whether anyone clicked or disclosed information.

## 9. My Key Takeaway

Before this challenge, I understood phishing primarily as a deceptive email containing a malicious link. What I found more interesting this time was how much of the attack happens before a person ever clicks anything.

Some messages exploit excitement, some exploit fear, and others exploit the desire to do one's job responsibly. The technical details matter, but so does understanding why a person might trust the message in the first place.

The three habits I want to retain are:

**Verify the source → Verify the destination → Verify the request.**

Cybersecurity is not about distrusting every message. It is about knowing when trust needs evidence.

## Reference

- [TryHackMe](https://tryhackme.com/) — Advent of Cyber 2026, Day 3: Gone Phishing (Tasks 1–4).

*All email investigations described here were performed in an authorized, simulated learning environment. Suspicious example domains are defanged for safety. This write-up focuses on learning and investigation rather than sharing the challenge flag.*
