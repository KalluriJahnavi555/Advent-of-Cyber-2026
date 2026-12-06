# Advent of Cyber 2026 | Day 2 — Password Security: The Predictability Problem

> A cybersecurity learning journal exploring how attackers think, how defenders respond, and why human behaviour matters.

**Platform:** TryHackMe — Advent of Cyber 2026  
**Topic:** Password Security  
**Mini-game:** PassSec — The Break-In   
**Scope:** Partial Day 2 walkthrough


I began Advent of Cyber with the warm-up challenge. Day 2 brought me to something most of us interact with every single day: passwords. What caught my attention was how closely password security is connected to human psychology. Our tendency to choose familiar things and take shortcuts can become a security weakness.

## The Challenge: What Happened in Wareville?

In the fictional story, McSkidy receives an alert confirming unauthorised access to SleighTrack, Wareville's mission-critical gift-tracking system. Multiple elf accounts have been compromised, and shipment routes across three regions have been modified. The affected accounts had predictable passwords such as `snowflake123`, `santa` and `wareville1`.

My task was to understand why these passwords were weak, learn what makes a password stronger and apply that knowledge through a game called PassSec. The story identifies weak passwords as a common problem, but does not establish the exact attack technique used.

## How I Worked Through the Challenge

### Step 1 — Understanding Why Passwords Become Weak

I started by looking at common password mistakes: dictionary words, personal information, keyboard patterns, predictable substitutions and password reuse. Poor password storage was another risk introduced in the lesson.

| Example | Why it is weak |
| --- | --- |
| `santa` | A familiar dictionary word |
| `qwerty123` | A keyboard pattern followed by numbers |
| `Tiger2024` | A word followed by a year |
| `P@ssword` | A common word with a predictable symbol substitution |

Apparently, replacing an `a` with an `@` is not as clever as it feels. Attackers know that trick too.

This helped me connect the password attacks I studied during Security+:

| Attack | How it works |
| --- | --- |
| Brute force | Systematically tries possible password combinations |
| Dictionary attack | Tests a prepared list of likely passwords |
| Credential stuffing | Reuses stolen username-password pairs across services |
| Password spraying | Tries one or a few common passwords against many accounts |

Password spraying is an additional related concept, not a separate exercise I performed here.

### Step 2 — Learning How to Build a Stronger Password

The lesson demonstrated how a weak password can be improved progressively:

```text
 dragon
   |
   v  Increase length
 dragoncastlefirekingdom
   |
   v  Introduce unrelated words
 marbletrumpetcactusrailway
   |
   v  Add character variety where needed
 A longer, less predictable password
```

The first improvement increased length, but the words still followed a common theme. The next improvement removed that obvious association. I understood that length alone is not enough if the password is highly predictable. Randomness matters, and complexity helps when it adds genuine unpredictability rather than familiar substitutions.

The lab recommends at least 16 characters. I also learned why every account should have a unique password: reusing even a strong password creates a risk if it is exposed elsewhere.

### Step 3 — Understanding Password Managers

The next part introduced the master password, which unlocks a password manager's encrypted vault. Rather than remembering a separate complicated password for every account, a password manager helps generate and store unique credentials. The master password itself needs to be long, unique and difficult to guess. Multifactor authentication (MFA), where supported, adds another layer of protection to the password manager account.

### Step 4 — Applying What I Learned in PassSec: The Break-In

I opened the PassSec static site within the TryHackMe room and attempted its first mini-game, **The Break-In**. It presented me with 20 passwords. My job was to classify each as either **Survives** or **Cracked**, based on whether it would withstand the game's password-guessing checklist.

I reviewed the passwords for familiar words, keyboard patterns, word-year combinations, predictable substitutions, length and randomness. After submitting my classifications, I reviewed the feedback to understand where I went wrong.

This was a browser-based simulation, so an AttackBox or virtual machine was not required. It was a password-classification exercise rather than actual password cracking with external tools.

## My Result — 17/20

I correctly classified 17 out of 20 passwords, giving me a score of **85%**. Here are the three I got wrong:

| Password | My answer | Correct answer in the game |
| --- | --- | --- |
| `xhqzvupmertbn` | Cracked | Survives |
| `7yQ$mK2pLxRt9nZ` | Cracked | Survives |
| `zprmvqxutbnhskcw` | Cracked | Survives |

Looking back at the feedback, I realised that I had underestimated passwords that were sufficiently long and apparently random, particularly lowercase-only strings. I needed to pay less attention to how complicated a password looked and more attention to how difficult it would be to predict.

This introduced an important distinction: **complexity is not the same as entropy**. Entropy describes uncertainty in the password-generation process. A long, securely generated random password can be stronger than a shorter, predictable password containing every character type.

Apparently, a password does not need to look like my keyboard had a nervous breakdown to be secure.

Surviving the game's checklist does not make a password uncrackable. Real-world resistance also depends on how it was generated, the attack environment, password hashing and other security controls.

## Connecting This Challenge to CompTIA Security+

One thing I enjoyed was recognising concepts I had previously studied for Security+ (SY0-701), but seeing them in a practical context.

| Security+ concept | Connection to the challenge |
| --- | --- |
| Authentication and Identity and Access Management (IAM) | Weak credentials undermine authentication. |
| Password attacks | Predictability creates opportunities for password guessing and credential reuse. |
| Password management and MFA | Unique credentials, password managers and additional authentication factors reduce risk. |
| CIA triad — Integrity | Unauthorised modification of shipment routes directly violates data integrity. |
| Security monitoring | The Security Operations Center (SOC) alert illustrates detection and investigation. |
| Security awareness | Helping users understand predictable habits can reduce avoidable risks. |

Monitoring, incident response and MFA are connected defensive concepts, not controls I configured or tested in this mini-game.


## Thinking Like an Attacker and a Defender

From an attacker's perspective, the question is: *What makes this password predictable?*

From a defender's perspective, the question is: *How can we make secure behaviour easier while reducing password-based attacks?*

### Understanding the Attack Flow

Human habits and predictable passwords
            ↓
Password guessing attempts
            ↓
Potential account compromise
            ↓
Unauthorised access to systems
            ↓
Potential data modification or exposure
            ↓
Business impact

### Connecting Attacks with Defensive Controls

| Attacker's Opportunity | Defender's Countermeasure |
|---|---|
| Short passwords | Longer, randomly generated passwords |
| Common dictionary words | Randomly generated passphrases |
| Predictable character substitutions | Genuine randomness |
| Password reuse | Unique passwords and password managers |
| Stolen credentials | Multi-factor authentication (MFA) |
| Repeated login attempts | Rate limiting and authentication monitoring |
| Compromised accounts | Least privilege and access controls |

What I found interesting is that an attacker looks for shortcuts, while a defender tries to eliminate those shortcuts without making security unnecessarily difficult for users.

### Connecting This to My SAP BW Experience

My SAP BW experience also helped me relate to this scenario. If someone gained unauthorised access to an enterprise account, the damage would depend on the permissions assigned to that account. This could potentially lead to unauthorised access to reports, data modification, or disruption of business processes.

Authentication protects the entry point, while authorisation determines what an authenticated user is permitted to do.

This helped me understand why strong passwords, MFA, least privilege and continuous monitoring are complementary security controls rather than independent concepts.

A strong password protects the entrance. Appropriate permissions limit the damage if that entrance is compromised.


## My Takeaway

I went into this challenge thinking I knew what a strong password looked like. Three wrong answers later, I realised that appearance was not the right measure of strength.

What stayed with me was the relationship between human behaviour and cybersecurity. We naturally look for patterns that are easy to remember, while attackers look for those same patterns because they are easy to predict. Understanding that relationship makes password security feel less like a list of rules and more like a problem worth understanding.

**Length expands the possibilities. Randomness makes them harder to predict. Uniqueness limits the damage.**

---

*This is my personal learning journal based on TryHackMe's Advent of Cyber 2026 Day 2 material and my first PassSec mini-game attempt. The remaining mini-games are outside the scope of this post. All password examples are public demonstration values, not passwords to use for real accounts. No challenge flags are disclosed.*
