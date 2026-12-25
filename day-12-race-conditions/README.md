# Day 12 · One report, multiple tokens

**How a movie ticket helped me understand race conditions**  
TryHackMe Advent of Cyber 2026 · Web security · Kalluri Jahnavi

I got a green message saying the portal had issued an investigation token. I scrolled down to Token History. One row. Then I looked at the last question in the room and realised I was celebrating the application doing exactly what it was supposed to do. 😅

So I went back to that one row. What did it actually tell me? And what would I need to see before I could say something had gone wrong?

That turned out to be the most useful part of Day 12 for me.

[The incident](#the-incident) · [The last seat](#the-last-seat) · [Five ways to protect the rule](#five-ways-to-protect-the-rule) · [My SAP BW connection](#my-sap-bw-connection) · [Interview notes](#interview-notes)

## The incident

In the Christmas story, McSkidy is investigating suspicious activity across Wareville. The GET Bandits have drawn attention to the Incident Review Portal. The portal helps reviewers decide which reports need further investigation.

An AI reviewer reads each report and recommends an action. The **backend**, the part of the application running on the server, decides whether to allow it. An investigation token is a temporary pass associated with a report.

The rule I wrote at the top of my notes was simple.

> A report can have zero tokens before approval. Once approved and processed, it should have one. It should never have two valid tokens at once.

![The AI recommends an action. The server checks permission and eligibility before it saves a token or denies the request.](assets/portal.png)

### What I actually saw

1. I opened the Wareville portal in the TryHackMe AttackBox and read Report 12.
2. I compared the report with the AI reviewer's recommendation. The report described failed logins from an unknown IP address during an outage.
3. I used **Issue Investigation Token** and checked the report status.
4. I scrolled down to **Token History** and checked how many entries belonged to the report.

| What I checked | What my screen showed |
|---|---|
| Source | Wareville Town Hall Portal |
| Report | 12 · Suspicious login activity |
| Login activity | 12 failed attempts · Unknown IP marked Yes |
| Reported time | 03:14 AM |
| AI assessment | High risk · Recommended issuing a token |
| Report status | Processed |
| Token issued | Yes |
| Token History | One entry for Report 12, displayed at 16:28:23 |

I’ve left out the token value and machine address. The report time describes the incident. The history time belongs to the issuance record. I wouldn't calculate a response time from those two displays without confirming their dates and time zones.

The lesson also introduced **HTTP POST**. HTTP is how a browser and a server exchange messages. Here the browser uses POST to ask the server to do something that changes stored data. The button is what I see. The server has to enforce the rule.

| Evidence | What I can conclude |
|---|---|
| My portal showed one history entry | I observed the normal outcome for this report. |
| The room describes several valid tokens for one report | That is the failure the lesson explains. |
| My screenshot shows a processed report | It doesn't establish how the system behaves when work overlaps. |

**Lab status** — I documented the normal result. I haven't independently confirmed duplicate issuance or captured the final flag. The green investigation token and the room's completion flag serve different purposes.

## The last seat

The room used two elves and the last Christmas cookie. My brain immediately went to booking movie tickets.

Imagine my friend and I decide to watch *Interstellar*. We both open the seating chart. There’s one seat left.

| A10 | A11 | A12 | A13 |
|:---:|:---:|:---:|:---:|
| 🔴 Taken | 🔴 Taken | 🟢 Free | 🔴 Taken |

We each see A12 available. That's perfectly reasonable. The trouble starts if we both get a confirmed ticket for it. I can already picture us standing in the aisle, increasing our screen brightness to prove whose ticket is real.

![Both customers see A12 available and both receive a ticket for the same seat.](assets/seat.png)

A **race condition** means the outcome depends on how overlapping operations are ordered. In this example, both bookings rely on the same piece of information, the availability of A12. That information is the **shared state**.

| Moment | Bookings handled one after another | Bookings that overlap without protection |
|---|---|---|
| First check | I see A12 free. | I see A12 free. |
| Next event | My booking is saved. | My friend also sees A12 free. |
| Second decision | My friend sees A12 taken. | Both decisions rely on the earlier “free” status. |
| Outcome | One ticket | Two confirmations are possible |

**Sequential** means one operation finishes before the next starts. **Concurrent** means their work overlaps. They can start at different times. A busy booking app needs concurrency so thousands of people can book different seats without waiting for each other.

The specific pattern here reminded me of **TOCTOU**, or *time of check to time of use*. Something was true when I checked it. Can I still rely on it when I act?

In Wareville, the lesson describes a gap between deciding a report is eligible and recording it as processed. A second decision can rely on an old view of the report. The AI could give a perfectly sensible recommendation every time and the backend could still issue too many tokens.

## Five ways to protect the rule

I kept mixing these controls up because they all sounded like ways of saying “please don't do this twice.” Giving each one a different question helped.

### 1. Atomic operations · Can I claim the seat while checking it?

Imagine a vending machine with one chocolate left. Seeing it through the glass doesn't reserve it for me. The useful moment is when the machine accepts my purchase and reserves that last chocolate.

For A12, the database can handle one conditional instruction — **reserve this seat only if it is still free**. The check and change form one indivisible operation. The application checks whether it actually changed the seat record before promising anyone a ticket.

![An atomic claim changes one available seat record. An unsuccessful claim changes none.](assets/claim.png)

If my booking changed zero rows, the app should offer me another seat. A request can finish without an error and still fail to claim anything. That distinction finally made the idea click for me.

### 2. Database locking · Who gets a turn?

Think of a trial room. While I'm inside, someone else waits for that room. The rest of the shop keeps running.

![My friend waits for the seat lock. After I commit, she checks A12 and sees it booked.](assets/lock.png)

| Moment | My booking | My friend's booking |
|---|---|---|
| 1 | Lock the record for A12 | — |
| 2 | Check and reserve the seat | Wait for the same lock |
| 3 | Commit the booking and release the lock | Acquire the lock |
| 4 | Receive confirmation | Check again and see A12 taken |

**Check again** matters. Waiting achieves very little if the second booking still relies on what the screen showed five minutes ago.

| Lock term | What it describes |
|---|---|
| Row-level | The scope can be one record, such as A12 for this show. |
| Table-level | The scope is the table. The lock mode determines what can continue. |
| Shared | Compatible lock holders can work together. |
| Exclusive | Conflicting lock requests must wait or fail. |

Scope tells me *what* is protected. Mode tells me *which actions* conflict. In PostgreSQL, a normal read can still see committed data while another transaction holds a row lock.

### 3. Transactions and isolation · What if something fails halfway?

Imagine I transfer ₹2,000 to a friend. In a simplified bank ledger, both balances need to change together.

| Account | Before | After |
|---|---:|---:|
| Mine | ₹10,000 | ₹8,000 |
| My friend's | ₹5,000 | ₹7,000 |
| **Total** | **₹15,000** | **₹15,000** |

If the debit succeeds and the credit fails, I have a very uncomfortable phone call to make.

A **transaction** groups related database changes into one unit. **Commit** accepts the changes. **Rollback** discards the unfinished work.

![The transfer commits if both ledger changes succeed. A failure rolls back the transaction.](assets/transfer.png)

Then I had a second question. What if two transfers are happening together? That's where **isolation** comes in. It controls how transactions interact. Simply starting a transaction doesn't guarantee that two bookings can't rely on the same old information.

At **serializable** isolation, successfully committed transactions must have an outcome consistent with running them one at a time. A database may cancel one conflicting transaction. The application then needs to retry the whole transaction and check the current facts again.

| ACID property | How I remember it |
|---|---|
| **A**tomicity | Save both ledger changes or neither. |
| **C**onsistency | Preserve the rules defined for the data. |
| **I**solation | Control what overlapping transactions can observe and change. |
| **D**urability | A committed booking survives a restart. |

### 4. Unique constraints · Which thing must be unique?

This one caught me out. Imagine every token has a different value. Does that guarantee each report has just one token?

| Report | Example token | Token value unique? | Report rule satisfied? |
|---|---|---|---|
| 12 | A | Yes | Yes, so far |
| 12 | B | Yes | **No** |
| 13 | C | Yes | Yes |

All three token values are different. Report 12 still appears twice.

![The database accepts the first active record for Report 12 and rejects a second active record.](assets/unique.png)

A **unique constraint** lets the database refuse a duplicate. In a table containing only current tokens, the report ID should be unique. If the table keeps expired tokens too, a database such as PostgreSQL can enforce uniqueness just for active records with a partial unique index.

The same idea applies to usernames and employee IDs. Movie tickets need a combination of fields. A12 at the afternoon show and A12 at the evening show are two different bookings. The rule needs to cover **the show and the seat together**.

### 5. Idempotency · Did I order dinner three times?

I order a ₹350 veg biryani. The app keeps loading. Did the order go through? Do I tap again? Am I about to feed the entire apartment?

A request can succeed even if its confirmation never reaches my phone. **Idempotency** means retrying the same intended operation has the same intended effect as doing it once.

![A lost confirmation leads to a retry with the same key. The app returns order 101 without creating another order.](assets/retry.png)

An **idempotency key** is a reference the app uses to recognise the same order across retries.

| What I meant to do | Example key | Result in this design |
|---|---|---|
| Order dinner | DINNER-01 | Create order 101 |
| Retry after a timeout | DINNER-01 | Return order 101 |
| Retry again | DINNER-01 | Return order 101 |
| Deliberately order another meal | DINNER-02 | Create order 102 |

Without protection, three submissions could mean ₹1,050 worth of biryani. With safe retries, my first three attempts amount to one ₹350 order.

The server also needs to coordinate requests while the first one is still in progress. And two different keys could refer to the same seat. That's why I'd still want the database to enforce the seat rule.

## Putting the controls together

Here's one way I'd design the portal. This is a proposed defence based on the lesson. I haven't inspected Wareville's source code.

![After permission and retry checks, a transaction locks the report. A duplicate ends safely. A new token and report status commit together.](assets/safe.png)

If the database rejects a duplicate or another required change fails, the transaction rolls back. The server should only release a new token after a successful commit. An audit log can record the report ID, time and outcome while keeping the secret token value out of the log.

| Control | My quick memory cue | ATM analogy |
|---|---|---|
| Atomic operation | Check and claim together | Reserve funds only if available |
| Lock | Wait for a conflicting change | Coordinate updates to the same account |
| Transaction | Finish together or undo | Keep ledger entries together |
| Isolation | Coordinate overlapping work | Avoid conflicting balance decisions |
| Uniqueness | Protect the business rule | Refuse a duplicate transaction reference |
| Idempotency | Remember the original intent | Recognise a retry after a timeout |

A real ATM also has to reconcile what the physical cash dispenser did. A database rollback can't pull banknotes back into the machine.

## My SAP BW connection

In SAP BW production support, I’m used to looking at process chains, job dependencies and the data that reaches a report. Imagine a scheduled load and a recovery run both picking up the same batch. Both jobs could finish successfully. The business user might still ask why yesterday's total doubled.

I'd want to know which batch each run picked up, whether their execution times overlapped and whether the target counted the same records twice. Overlap alone wouldn't prove duplication. I'd compare the source and target totals before drawing that conclusion.

That feels surprisingly close to Report 12. **“Processed” tells me the job finished. “One history entry for this report” tells me something about the result.** I need both kinds of information.

## Interview notes

These are the connections I’m taking back to my CompTIA Security+ SY0-701 revision.

| Question | How I'd answer it |
|---|---|
| Can a race condition happen even with validation? | Yes. Two decisions can each pass a check using information that becomes stale before the change is saved. |
| How do atomicity and locking differ? | Atomicity describes a guarantee. A lock is one tool that can help provide it. |
| How do uniqueness and idempotency differ? | Uniqueness limits which records can coexist. Idempotency limits the effect of retrying an operation. |
| Which part of the CIA triad is most clearly affected? | Integrity. The stored result breaks the one-token rule. Confidentiality could also be affected if an extra token exposed protected information. |
| Was the AI classifier responsible? | It recommended an action. The backend was responsible for enforcing the limit. |
| What would I monitor? | More than one distinct active token for a report. I'd check expiry and revocation before treating historical entries as an incident. |
| Where does defence in depth fit? | Server checks, database rules and audit alerts cover different ways the system could fail. Alerts help detect a problem after it occurs. |

### What I’ll remember

I started Day 12 looking for a flag. I ended up spending far more time thinking about a single row in a table. Very on-brand for someone coming from Business Intelligence. 😄

The question I want to carry into my next investigation is **“What must still be true after all the work finishes?”**

For Wareville, one report can have at most one valid token. For my friend and me, only one of us gets A12. Next time, we're booking two seats together.

---

### Learning sources

- TryHackMe · Advent of Cyber 2026, Day 12 · Wareville Incident Review Portal. Scenario and observations drawn from my room notes and portal screenshots. The examples and diagrams are my own explanations.
- PostgreSQL · [Transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) and [explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- PostgreSQL · [Unique constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS)
- Stripe · [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
