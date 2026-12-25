# Let Myself In | How a bank login confused finding an account with proving identity

**TryHackMe · Advent of Cyber 2026 · Room completed 100%**

In SAP BW production support, a job can finish successfully and still leave me with a question. Did the right data reach the report?

I found myself asking a similar question in this room. The database returned a result. **What exactly did that result prove?**

## The Bank of Wareville incident

A holiday giveaway promised everyone in Wareville a fully paid December off. Honestly, I understand why nobody wanted to ask too many questions. 😅

McSkidy stayed behind at the Security Operations Centre (SOC). An alert linked the GET Bandits to the Bank of Wareville’s admin portal. They had gained access without a valid password and left their Operation Files on the dashboard.

My task in this browser-based simulation was to understand how the login failed, reach the dashboard and explain how the bank could prevent it from happening again.

## What I observed

1. **I started with the login form.** It looked ordinary until I noticed the Query Preview panel. It showed how the application turned the details entered on screen into a database request.
2. **I followed the request.** SQL stands for Structured Query Language. A query is a request we send to a database. In the room’s simplified example, the query was supposed to find a record matching both login details.
3. **I compared the expected result with the actual result.** The application mixed user input into the SQL instructions. That allowed the input to change which records matched. The example showed multiple accounts coming back, and the application accepted the first result as a successful login.
4. **I confirmed the impact.** I reached the simulated admin dashboard and submitted the flag successfully. I’ve left it out so the next learner can find it independently.
5. **I reviewed the safer design.** The dashboard compared the original query with a parameterised version. Seeing them side by side helped me understand where the application lost control of the query.

## Where the login went wrong

**SQL injection** was the vulnerability. User input could change the meaning of a database instruction. **Authentication bypass** was the outcome. The portal let someone in without verifying their identity.

Imagine walking into a bank and giving the cashier your name. They find an account under that name. Great. Would you expect them to hand over the money already?

That missing identity check is what made the example click for me.

![The lab accepts a returned row as proof of identity. A safer design looks up the account and verifies the password before creating a session.](assets/login-flow.png)

The preview panel made the problem easy to see. Removing it would hide the query from visitors, but the application would still build the same unsafe query.

## How I’d explain the fix

Think of a customer called **O’Connor**. The apostrophe belongs in their name. Asking customers to change their surnames would be quite a customer support strategy.

With a **parameterised query**, the developer defines the SQL instructions first and supplies the customer’s name separately as a value. The database treats the whole name as data. The punctuation stays part of the name.

| What could go wrong | What I’d recommend | Why it helps |
| --- | --- | --- |
| Input changes the database request | Use prepared statements with bound values | Keeps the query structure separate from user input |
| Finding an account is enough to log in | Verify the submitted password against the stored password hash before creating a session | Confirms the person knows the password |
| A signed-in user can open an admin page | Check admin permissions on the server for every protected request | Enforces what each user is allowed to do |
| The application can access more data than necessary | Give its database account only the permissions it needs | Limits the damage if the application is compromised |
| Visitors can see internal queries | Disable production query previews and keep passwords out of logs | Reduces exposure of internal details and credentials |

The room used a simplified password comparison to illustrate the query. In a real application, I’d expect a dedicated password verification library and salted password hashes. A hash is a one-way representation used to verify a password without storing the original text.

## Connecting the dots with Security+ and SAP BW

While preparing for CompTIA Security+ SY0-701, I learned to separate **authentication** (who are you?) from **authorisation** (what can you access?). This room gave me a concrete way to remember both.

In reporting terms, signing in establishes my identity. Whether I can view a particular business unit’s figures is a separate decision. Even a perfectly valid login shouldn’t automatically give me access to every report.

The same distinction helped me think through the CIA triad.

- **Confidentiality** was the clearest impact. The dashboard exposed restricted information.
- **Integrity** could be affected if the account could change records.
- **Availability** could be affected if the account could interrupt a service.

The room demonstrated access. I didn’t see evidence that anyone changed bank records or disrupted the service.

## What I’d ask during an incident review

I’d start with the timeline. When did the portal create the session? Was there a corresponding successful identity check? Which protected resources did that session access?

I’d compare the application’s authentication events with dashboard access logs. A missing event could also mean incomplete logging, so I’d verify what the system records before drawing conclusions.

## My interview takeaway

> **Would a stronger password have prevented this incident?**
>
> No. The portal accepted a database result without reliably verifying the password. I’d fix how the application builds its queries, verify credentials before creating a session and check admin permissions separately.

The habit I’m carrying over from SAP BW is simple. When a system says “success,” I want to know **what it actually checked before it said yes.**

---

*Learning source — TryHackMe, “Let Myself In,” Advent of Cyber 2026. Written from my experience in the authorised training simulation.*

*Further reading — [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)*
