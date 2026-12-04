# Advent of Cyber 2026 | Day 1 — The Uninvited Guest

> A beginner's journey into cybersecurity, one investigation at a time.

**Platform:** TryHackMe | **Environment:** ElfOS (simulated Windows workstation)  
**Focus:** User accounts, privileges, security logs and incident investigation  
**Status:** Investigation in progress


## What is the challenge?

In the fictional town of Wareville, McSkidy, the Security Operations Centre (SOC) lead, notices unexpected activity on her workstation after the residents have left. The objective is to identify an unauthorized account by reviewing existing users, administrative privileges, account creation events and successful logons, then cross-checking the evidence with internal announcements and emails.

The residents left at **18:00 on 30 November 2026**, and McSkidy returned at around **08:00 on 1 December 2026**. That gives me a 14-hour window to investigate overnight activity. Earlier events can also help explain how the suspicious account appeared in the first place.

Basically, someone might have entered the workshop without an invitation, and my job is to figure out which digital identity they used. Christmas detective mode: activated.

## A little foundational understanding

Before investigating the logs, I needed to understand how a computer manages identities and permissions.

A local user account is an identity managed on an individual computer. The operating system (OS) manages these accounts and enforces access permissions. A standard user can generally run applications and manage their own files, while members of the Administrators group can perform elevated system-wide operations, subject to security controls.

One distinction I found important was that **Administrator** is the name of a built-in account, whereas **Administrators** is the name of a group. An account tells us who is accessing the system; its privileges help determine what it can do.

Windows Event Viewer, meanwhile, allows us to examine recorded security events. The two Event IDs I used in this challenge were:

| Event ID | Meaning | Why it matters |
| --- | --- | --- |
| `4720` | A user account was created | Helps identify when a new identity appeared and which account created it. |
| `4624` | An account successfully logged on | Helps identify successful authentication activity, its time and logon type. |

A successful logon does not necessarily mean the activity was authorized. This is something I wanted to keep in mind throughout the investigation.

## My investigation — step by step

### Step 1: Identify the existing local user accounts

I opened the simulated Wareville workstation using the **View Site** option and navigated to **Local Users and Groups → Users**. This showed me eight local accounts.

| Account | Name or description shown |
| --- | --- |
| `Administrator` | Built-in administrative account |
| `betti_user` | Betti Dangs |
| `buzz` | Buzz |
| `Guest` | Built-in guest account |
| `holly` | Holly — Town Records |
| `McSkidy_Admin` | McSkidy — SOC Lead |
| `svc_backup` | Nightly backup service account |
| `vihari` | Vihari — IT Lead |

This step is called **user account enumeration**. I needed to establish which identities existed before I could investigate whether any of them should not have been there.



### Step 2: Understand who has administrative privileges

The next check is **Local Users and Groups → Groups → Administrators**. Group membership matters because an unauthorized account with administrative privileges could make sensitive changes to the workstation, including creating accounts or modifying security settings.

The account list alone does not establish the membership of the Administrators group, so I have not recorded any unverified group members as findings. This check remains to be documented with its own evidence.

This connects directly to the principle of least privilege: an identity should receive only the access necessary for its responsibilities.

### Step 3: Investigate newly created accounts — Event ID 4720

I opened **Event Viewer → Windows Logs → Security → Filter Current Log** and entered `4720` to isolate account creation events. Instead of reading every log, I could now focus on the specific activity I was investigating.

I found three account creation events:

| Date | Time | Created by (Subject) | New account |
| --- | --- | --- | --- |
| 18 Nov 2026 | 11:20:14 | `vihari` | `holly` |
| 29 Nov 2026 | 23:47:36 | `Administrator` | `betti_user` |
| 30 Nov 2026 | 10:05:22 | `vihari` | `buzz` |

The account creation event contains two important pieces of information: the **Subject**, which identifies the account that performed the action, and the **New Account**, which identifies the account that was created.

What caught my attention was `betti_user`. While Holly and Buzz were created by Vihari, the IT Lead, during daytime hours, Betti's account was created by the built-in Administrator account at almost midnight. That difference made it worth investigating further, but it was not enough to declare it malicious.


### Step 4: Investigate successful logons — Event ID 4624

I changed the Event Viewer filter to `4624`. There were 12 successful logon events in the available Security log. I examined the entries around the overnight investigation window and also looked at earlier activity that could explain the creation of the suspicious account.

| Date and time | Account | Logon type | Observation |
| --- | --- | --- | --- |
| 29 Nov, 23:41:09 | `Administrator` | 10 — Remote Interactive | Earlier privileged remote logon |
| 30 Nov, 22:15:31 | `vihari` | 10 — Remote Interactive | Overnight activity; authorization needs verification |
| 1 Dec, 02:00:03 | `svc_backup` | 5 — Service | Consistent with the account's stated backup purpose |
| 1 Dec, 03:12:47 | Not yet verified | Not yet verified | Overnight logon requiring further investigation |
| 1 Dec, 08:00:12 | `McSkidy_Admin` | 2 — Interactive | Expected morning logon |

There was also a successful logon on 29 November at 23:52:10, shortly after `betti_user` was created. I still need to examine that event's account name and logon type.

One useful thing I learned here is that a successful logon does not always mean someone physically sat in front of a computer.

| Logon type | Meaning |
| --- | --- |
| 2 | Interactive — local sign-in |
| 5 | Service — a service logs on to perform its work |
| 10 | Remote Interactive — commonly associated with Remote Desktop |

I noticed that successful logons appeared at around 2 AM on several consecutive days. The 1 December event was confirmed to be `svc_backup`, a service account. The earlier 2 AM events still need to be checked before I can establish that they were all the same service.

This reminded me of SAP BW production support. A process chain running at 2 AM is not necessarily a problem if it is scheduled to run at that time. Similarly, a SOC analyst needs to understand what normal activity looks like before treating a deviation as suspicious. That is the idea behind **behavioural baselining**.



### Step 5: Correlate the evidence and build a hypothesis

Instead of treating account creation and logon events as unrelated records, I arranged the relevant events in chronological order.

| Date | Time | Event | Evidence |
| --- | --- | --- | --- |
| 29 Nov | 23:41:09 | 4624 | `Administrator` successfully logged on remotely. |
| 29 Nov | 23:47:36 | 4720 | `Administrator` created `betti_user`. |
| 29 Nov | 23:52:10 | 4624 | Another successful logon; identity not yet verified. |

```text
Administrator remote logon (4624)
              |
              | 6 minutes and 27 seconds later
              v
betti_user account creation (4720)
              |
              v
Another successful logon (4624)
  Account identity still to be verified
```

The sequence made me consider whether someone might have obtained access to the Administrator account and created another identity to retain access to the workstation. In cybersecurity, maintaining access in this way is a form of **persistence**.

At this stage, `betti_user` is my strongest suspect, not a confirmed malicious account. The timestamps and account names support the hypothesis, but do not prove that the remote logon and account creation came from the same session or that the Administrator credentials were stolen.

### Step 6: Check the alibis and contain the incident

The remaining part of the challenge is to compare the suspicious accounts against the Notice Board and Mail, verify the Administrators group membership and inspect the remaining logon records. A legitimate explanation, such as authorized onboarding, maintenance or scheduled backup work, can help distinguish normal activity from unauthorized access.

Once the imposter is confirmed in the lab, the containment step is to open **Local Users and Groups → Users → suspicious account → Properties → General**, select **Account is disabled** and click **Apply**.

Disabling is different from deleting: the account record is retained while new logons are blocked. In a real incident, existing sessions may need to be terminated separately, evidence preserved and other persistence mechanisms investigated.

I have not yet documented the final containment action, flag or root cause. I will update this section only after verifying the remaining evidence.

## How this connects to CompTIA Security+

| Security+ concept | How it appeared in this challenge |
| --- | --- |
| Identity and Access Management (IAM) | Identifying and reviewing local user accounts. |
| Authentication | Examining successful logons through Event ID 4624. |
| Authorization and least privilege | Understanding user groups and administrative access. |
| Privileged access | Investigating the use of the built-in Administrator account. |
| Logging and monitoring | Filtering and examining security events in Event Viewer. |
| Anomaly detection | Identifying unusual account creation and logon patterns. |
| Event correlation | Connecting account creation and authentication events in a timeline. |
| Persistence | Considering whether an unauthorized identity was created to retain access. |
| Incident response — containment | Understanding how disabling a confirmed malicious account blocks new logons. |

These concepts relate to SY0-701 objectives 4.4 (security monitoring), 4.6 (identity and access management), 4.8 (incident response) and 4.9 (data sources supporting investigations). The individual Windows Event IDs are additional practical knowledge, rather than explicitly listed exam objectives.

## Where the investigation currently stands

| Investigation item | Result |
| --- | --- |
| Local accounts identified | 8 |
| Account creation events reviewed | 3 |
| Successful logon events available | 12 |
| Strongest suspect | `betti_user` — pending confirmation |
| Administrators group membership | Pending evidence |
| Employee of the Month and new intern | Pending Notice Board / Mail verification |
| Root cause | Not confirmed; the lab hints at password security |
| Account disabled and flag | Pending verification |

## What this challenge changed in my understanding

Earlier, I understood concepts such as authentication, persistence and incident response mostly as individual topics from Security+. Here, I could see how they connect within the same investigation.

What I found most interesting was that a log marked **Audit Success** could still be part of a suspicious sequence. The system might successfully authenticate an identity without knowing whether the person using that identity is actually authorized to do so.

It also made me realize how useful my existing experience with monitoring and troubleshooting is. The technology is different, but the habit of checking timestamps, comparing normal and abnormal behaviour, and following evidence instead of jumping to conclusions still matters.

I started this challenge thinking I was simply going to find a suspicious user account. I ended up learning why the story behind an account matters just as much as the account itself.

**My takeaway:** A successful logon tells me that access occurred. It does not, by itself, tell me that the access was legitimate.

---

*This write-up documents my learning in an authorized TryHackMe simulated environment. Observations are based on the lab evidence reviewed so far; suspected malicious activity is distinguished from confirmed findings.*
