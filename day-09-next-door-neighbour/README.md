# Advent of Cyber 2026 — Day 9: Next Door Neighbour

**Topic:** Insecure Direct Object Reference (IDOR) · Broken Access Control · Web Application Security  
**Platform:** TryHackMe | **Learning path:** Advent of Cyber 2026  
**Environment:** Authorized TryHackMe lab

> One number changed. The login stayed the same. The data belonged to someone else.

## 1. Where this fits in my learning journey

I started Advent of Cyber with the warm-up challenge to get comfortable navigating an unfamiliar security lab and thinking through problems rather than just memorizing terminology. After completing my CompTIA Security+ certification, I wanted to see how those foundational concepts actually show up in applications.

Today, I am exploring web application security through a deliberately vulnerable subscriber portal. I am still learning which area of cybersecurity I want to specialize in, so each challenge is an opportunity to understand both the attack and the defence.

Earlier, directory brute forcing taught me that discovering a web resource is different from being authorized to access it. Day 9 takes that idea one step further.

## 2. The challenge

In the fictional Wareville Gazette subscriber portal, McSkidy has her own legitimate subscriber account. The concern is whether another subscriber's account information can be accessed without permission.

The exercise demonstrates that a valid login is not enough to protect private data. The portal accepts an account identifier from the browser but fails to verify whether the logged-in user is allowed to access the requested account.

The goal is to understand the weakness, observe it in the controlled lab, and identify the correct defensive control — not just find a flag.

### Learning objectives

- Understand IDOR and how it relates to broken access control.
- Recognize object identifiers in an HTTP request.
- Distinguish authentication from authorization.
- Understand enumeration and horizontal privilege escalation.
- Explain why encoding or randomizing IDs does not replace permission checks.
- Connect the issue to Security+ and enterprise reporting security.

![Day 9 lab sequence](assets/01-lab-journey.png)

## 3. Before touching the lab: what is IDOR?

IDOR stands for **Insecure Direct Object Reference**. It is an access control weakness where an application uses a user-controllable identifier to retrieve or operate on an object but fails to enforce the required permissions.

An object could be a user account, report, order, invoice, document or another database record. There is nothing inherently wrong with representing objects using IDs. The problem is trusting an ID as if it were proof of permission.

Imagine a hotel coat check. I have ticket 54, but I ask for coat 55. If the attendant hands it to me without verifying that I am entitled to it, the problem is not the numbering system. It is the missing check.

Apparently, sometimes a security vulnerability is less about breaking a lock and more about discovering that nobody installed one in the first place.

## 4. Practical walkthrough — one number away

The following walkthrough describes the actions demonstrated in the room. I am keeping lab credentials, private records and the challenge flag out of this public write-up. All testing belongs strictly inside the authorized lab environment.

### Step 1 — Set up the virtual environment

Start both the TryHackMe AttackBox and the target Lab Machine and allow the target to boot.

The **AttackBox** is the testing workstation, while the **Lab Machine** hosts the intentionally vulnerable application. The browser on the AttackBox communicates with the target over the lab network. No specialized exploitation tool is needed for this exercise.

<!-- Optional: place your own redacted setup screenshot in assets/screenshots/ and insert it here:
![Lab environment setup](assets/screenshots/01-lab-setup.png)
-->

### Step 2 — Sign in to the subscriber portal

Open the target application using the assigned lab machine address and sign in with the provided training credentials. The portal displays McSkidy's subscriber details.

At this point, accessing her own account is an expected operation. A normal-looking response alone does not demonstrate that authorization is working correctly.

<!-- Optional: add a redacted screenshot of the signed-in portal here:
![Own subscriber account](assets/screenshots/02-own-account.png)
-->

### Step 3 — Inspect the browser address bar

The URL contains a query parameter identifying the account:

```text
http://MACHINE_IP/account.php?user_id=54
```

![URL anatomy](assets/02-url-anatomy.png)

| Component | Meaning |
|---|---|
| `http://` | Protocol used to communicate with the web server |
| `MACHINE_IP` | Placeholder for the assigned lab server address |
| `/account.php` | Path of the requested application resource |
| `?` | Starts the query string |
| `user_id` | Query parameter name |
| `54` | Value referring to McSkidy's account |

The browser sends a GET request, and the server uses the account identifier to decide which record to retrieve. Importantly, values supplied by a client are not proof of permission.

### Step 4 — Test a different object using the same session

Within the authorized exercise, the room asks me to change only the account identifier and observe whether another subscriber's record is returned.

The important part is that the identity of the signed-in user does not change. The application accepts a request for a different object without performing the required access check.

If a correctly protected application receives this request, it should deny access unless the authenticated user has permission to view that object. The vulnerable lab instead demonstrates unauthorized disclosure.

![Vulnerable request flow](assets/03-idor-vulnerable-flow.png)

<!-- Optional: add a redacted screenshot showing only the changed query parameter and the fact that a different account loaded. Remove names, addresses, notes, cookies and other sensitive values:
![Object-level access test](assets/screenshots/03-object-access-test.png)
-->

### Step 5 — Understand enumeration and the room's objective

The room uses predictable numerical identifiers. That makes discovering other account references easier. Systematically discovering resources or identifiers is called **enumeration**.

The challenge directs the learner to locate the security head's account notes in the training portal. The parameter-name answer is `user_id`. I have not included the flag or its exact value here; it is intended to be retrieved and submitted privately in the lab.

The key lesson is that enumeration makes the issue easier to discover, but missing authorization is what makes unauthorized access possible. In a real system, testing should be explicitly authorized and limited to the agreed scope; stop once sufficient proof is collected.

### Step 6 — Identify the root cause

My takeaway is that the portal answers only the first of these two questions:

1. **Authentication:** Who is making the request?
2. **Authorization:** Is that user permitted to access this particular object?

The login is valid, but the object-level permission check is missing. That is why the same session can receive another user's information.

![Authentication and authorization are separate checks](assets/04-authentication-authorization.png)

### Step 7 — Understand why hiding the number is not a fix

Task 3 introduces two tempting alternatives to directly addressing the permission check: encoding the ID and making it unpredictable. Both are worth understanding, but neither enforces authorization.

## 5. Task 3: Encoding is not encryption

Consider the value `54`. Base64 represents the text using a different character set:

| Representation | Value |
|---|---|
| Original text | `54` |
| Base64 encoded | `NTQ=` |
| Decoded text | `54` |

![Encoding and decoding](assets/05-encoding-vs-security.png)

As a separate learning exercise, these are harmless ways to demonstrate Base64 in Linux:

```bash
printf '%s' '54' | base64
printf '%s' 'NTQ=' | base64 -d
```

The first command encodes the original text. The second reverses the encoding. Neither needs a secret key.

Base64 is useful for representing data in a text-compatible format, but it is not designed to provide confidentiality. In other words, the identifier has changed its outfit, not its security.

| Concept | What it does | Security distinction |
|---|---|---|
| Encoding | Changes representation | Reversible without a secret key |
| Encryption | Protects confidentiality using cryptography | Authorized decryption requires the appropriate key |
| Hashing | Produces a digest | Designed to be hard to reverse; useful for integrity checks and other security applications |

## 6. Random identifiers: helpful, but not sufficient

Replacing sequential account IDs with unpredictable identifiers such as randomly generated UUIDs reduces the ease of guessing valid references. This can be useful as an additional layer of protection.

But a valid identifier might already be known to a user — for example, through a legitimately shared link or an unintended disclosure. It must not act as a substitute for the access policy.

![Enumeration and authorization are distinct](assets/06-enumeration-vs-authorization.png)

The distinction I want to remember:

- **Enumeration:** Discovering which objects exist.
- **IDOR:** Accessing or manipulating an object without the required permission because the application fails to check authorization.
- **Unpredictable identifiers:** Reduce discoverability but do not decide who is allowed to access the object.

## 7. What should the secure application do?

The server must derive the user's identity from a trusted authenticated session and enforce the applicable authorization policy for the requested object before returning data or performing an action.

That might involve ownership, explicit sharing permissions, tenant boundaries, roles or other business rules. An administrator or a delegated user may legitimately access objects they do not own if the policy permits it.

A secure implementation should:

- Deny access by default unless permission is established.
- Enforce object-level authorization on the server for every relevant request.
- Apply the same permission checks to read, update and delete operations.
- Make sure the data retrieved is limited to the authorized user's scope.
- Test both allowed and denied scenarios, including two users with equivalent roles but different records.
- Log relevant access-control events and monitor for unusual patterns without leaking sensitive data into logs.

A valid session with insufficient permission may receive a `403 Forbidden` response, or a policy may use `404 Not Found` to avoid revealing the existence of an object.

## 8. Attack / weakness versus defensive controls

| Attack technique or weakness | What it exposes | Recommended defensive controls |
|---|---|---|
| Manipulating an object identifier | Missing authorization on a specific object | Server-side object-level permission checks; deny by default |
| Enumerating predictable account references | Easier discovery of valid objects | Unpredictable IDs, rate limiting and monitoring, alongside authorization |
| Accessing a different user’s private record | Confidentiality loss | Ownership, tenant and access-policy validation; data minimization |
| Unauthorized changes or deletion (potential additional impact, not demonstrated here) | Integrity or availability risk | Enforce authorization for every relevant action |
| Repeated requests for unrelated objects | Possible enumeration or unusual access pattern | Audit logging, alerting and rate limiting |
| Relying on Base64 or hidden UI controls | False confidence in client-side restrictions | Treat browser input as untrusted; enforce permissions on the server |
| Access-control regression after a change | Reintroduction of the weakness | Negative authorization tests, peer review and security testing |

MFA and HTTPS remain valuable controls for authentication and transport security respectively. They do not repair missing object-level authorization.

## 9. Connecting this with my SAP BW and SAP BusinessObjects experience

Coming from an SAP BW production support and business intelligence background, I find it easier to relate this challenge to enterprise reporting.

Imagine two employees have legitimate access to a reporting portal. One works in Finance and another in Supply Chain. A Finance report has a reference ID used to retrieve it.

Even if both employees are authenticated, they should only receive the reports and data that their roles, business requirements and applicable data-level permissions allow. Hiding a report from the interface is not equivalent to enforcing those permissions on the underlying request.

![Hypothetical enterprise reporting authorization](assets/07-sap-bw-analogy.png)

This is a hypothetical analogy, not a vulnerability I found in SAP, my employer's environment, or any production reporting system. I have not claimed hands-on SAP security administration experience.

| What I understand from BI production support | Cybersecurity connection |
|---|---|
| Users rely on reports containing business data | Confidentiality and data classification |
| Reports and data providers have dependencies and scopes | Understanding resources and potential exposure |
| Enterprise applications distinguish users and access requirements | RBAC, least privilege, and object-level access control |
| Investigating incidents and unexpected behavior | Evidence-based investigation and root cause analysis |
| Validating changes and their downstream impact | Security regression testing and risk-aware change management |

My existing domain experience helps me ask better questions about how data flows, who should access it and what happens if a boundary is not enforced. The challenge gives me a safe way to connect those questions to web application security.

## 10. CompTIA Security+ (SY0-701) connections

| Domain / objective | How this lab connects |
|---|---|
| 1.1 — Security controls | Object authorization as a preventive technical control; access logging as a detective control |
| 1.2 — Fundamental security concepts | CIA, authentication, authorization, accounting and least privilege |
| 1.4 — Cryptographic solutions | Recognizing why encoding does not offer the confidentiality of encryption |
| 2.3 — Types of vulnerabilities | Understanding an application-level access control flaw |
| 2.4 — Indicators of malicious activity | Unusual or repeated requests may be relevant investigative signals; they are not proof by themselves |
| 2.5 — Mitigation techniques | Access control, least privilege, application security and monitoring |
| 4.3 — Vulnerability management | Identify, document, prioritize, remediate and validate a vulnerability |
| 4.4 — Security alerting and monitoring | Assessing access logs and potential suspicious behavior |
| 4.6 — Identity and access management | Correctly separating identity verification from permissions |

These are conceptual links to the Security+ syllabus rather than a claim that every objective is fully covered by this room.

![Security Plus connected concepts](assets/08-security-plus-map.png)

### CIA triad

- **Confidentiality:** The demonstrated unauthorized reading of a private record compromises confidentiality.
- **Integrity:** Could be affected if the same missing access controls permit unauthorized edits, but the screenshots do not demonstrate that.
- **Availability:** Could be affected if unauthorized deletion or disruption is also possible; that was not established in this exercise.

### Threat, vulnerability, risk and impact

| Term | Example in this challenge |
|---|---|
| Threat | An unauthorized user attempting to access other accounts |
| Vulnerability | The missing object-level authorization check |
| Threat event / exploitation | Requesting an object outside the user's permission scope and receiving it |
| Risk | The possibility and consequences of unauthorized disclosure or manipulation |
| Impact | Exposure of subscriber data; additional effects depend on the actions and information accessible |
| Control | Server-side permission validation, supported by logging and testing |

## 11. Connecting with earlier labs

| Earlier concept | Connection to Day 9 |
|---|---|
| HTTP requests | A browser communicates resource requests to a server |
| Web content discovery / directory brute forcing | Discovering paths is different from verifying access permissions |
| Sessions | Login establishes identity, which the server must use for authorization decisions |
| Password security | A strong password protects authentication, not every business resource |
| Encoding | Data representation is different from confidentiality and access control |

## 12. Interview-ready quick notes

**Q: What is IDOR?**  
An access control weakness in which a user-controllable object reference allows unauthorized access or actions because the application does not properly check permissions.

**Q: Does IDOR mean authentication is broken?**  
Not necessarily. The user can be correctly authenticated while authorization fails.

**Q: Is IDOR the same as BOLA?**  
They are closely related concepts. Broken Object Level Authorization (BOLA) is common terminology for this type of issue in APIs; IDOR emphasizes the insecure use of direct object references.

**Q: Is this horizontal privilege escalation?**  
Accessing another similarly privileged user's records is horizontal privilege escalation. Access to a higher-privileged person's record does not automatically mean the attacker gained that person's administrative role.

**Q: Why does Base64 not fix IDOR?**  
It is reversible encoding and does not validate permissions.

**Q: Will UUIDs fix it?**  
No. They reduce predictability but cannot replace access control.

**Q: What is the root-cause fix?**  
Server-side object-level authorization for every relevant request.

**Q: What is an appropriate test after remediation?**  
Verify that an authorized user can access permitted records and that a different user is denied access to an out-of-scope record, using authorized test accounts.

## 13. Quick revision cheat sheet

| Clue words | Think of |
|---|---|
| Who are you? | Authentication |
| Are you allowed to do this? | Authorization |
| Modifying an object ID to access another record | IDOR / broken object-level access control |
| Sequential discovery of identifiers | Enumeration |
| Another similarly privileged user's information | Horizontal privilege escalation |
| Reversible representation without a key | Encoding |
| Difficult-to-guess object reference | Unpredictable identifier, not a permission check |
| Private subscriber information disclosed | Confidentiality impact |
| Restrict access to only what is required | Least privilege |
| Permission verification before returning data | Server-side authorization |

**My one-minute recap:**

1. A browser sends a request containing an object identifier.
2. A valid session establishes identity.
3. Identity does not grant unlimited access.
4. Missing object-level permissions can lead to IDOR.
5. Predictable identifiers make enumeration easier.
6. Encoding, encryption in transit, and MFA are not substitutes for authorization.
7. Server-side access policies, negative tests and monitoring are essential.

## 14. Personal reflection

What I liked about this challenge is how something I had learned theoretically during Security+ became much more practical. I used to think of authentication and authorization as two definitions to remember for an exam. This exercise shows why confusing them can expose an entire application's data.

The most useful part for me is not how simple it is to change a number. It is how important one missing permission check can be.

As someone transitioning from SAP BW into cybersecurity, I want to get better at looking beyond whether a system is functioning and asking whether it is functioning securely. A system can return exactly what was requested and still be doing the wrong thing.

> Knowing the identifier of an object is not the same as having permission to access it.

## 15. References and learning ethics

- TryHackMe — Advent of Cyber 2026, Day 9: Next Door Neighbour (room material supplied for this learning write-up).
- OWASP — [Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- OWASP — [API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- CompTIA — Security+ SY0-701 foundational objectives.

This write-up is intended for educational purposes only. Testing is performed only where explicit permission has been granted. The diagrams are original learning summaries; any optional lab screenshots should be reviewed and redacted before publication.

---

**Part of my cybersecurity learning journey — connecting theory, practice and the dots in between.**
