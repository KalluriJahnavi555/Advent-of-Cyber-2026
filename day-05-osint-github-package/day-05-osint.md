# Day 05 — OSINT: Everybody Got the Same Email

**Advent of Cyber 2026 | TryHackMe | CyberHire: My Journey into Cybersecurity**

> Sometimes an attacker does not need to break into a system. The information needed to build an attack may already be publicly available.

| Challenge | Details |
| --- | --- |
| Theme | Open Source Intelligence (OSINT) |
| Lab | Wareville Gazette — fictional, authorized training environment |
| Focus | Public information exposure, web reconnaissance, metadata analysis and identity correlation |
| Tools used | AttackBox, Firefox, Linux terminal, ExifTool |
| Security+ connections | Reconnaissance, social engineering, access control, information disclosure and risk mitigation |
| Status | All three practical investigation questions answered correctly |

## Why I started this journey

After clearing CompTIA Security+, I wanted to move beyond theoretical understanding and actually experience how cybersecurity works in practice. As someone currently working in SAP BW production support, I am familiar with investigating failures, following evidence and connecting information from multiple systems. But cybersecurity is a different domain, and I wanted to build its fundamentals properly.

I started Advent of Cyber to explore both attacker and defender perspectives. I am still discovering which cybersecurity specialization suits me best; I am not committing to red teaming just because I am learning how attackers think. My first challenge was the warm-up, and the earlier days introduced operating systems, password security, phishing and Linux reconnaissance. Day 5 brought those concepts together through OSINT.

And honestly, what started as a simple newspaper website somehow became a lesson on IP addresses, Linux filenames, digital evidence, AI crawlers and why PDFs can be a little too talkative.

## 1. The challenge: what happened in Wareville?

In this fictional scenario, residents of Wareville received a suspicious holiday offer through email. Although the messages were part of the same campaign, each was tailored to its recipient using personal or professional details.

The challenge was to investigate how someone might have obtained that information without stealing credentials or exploiting a system. My task was to explore the Gazette website, identify an unlinked page, download an annual report and extract its metadata. I then correlated a username with the fictional staff information.

**The main question:** How can individually harmless pieces of information become a security risk when combined?

## 2. My investigation at a glance

![Investigation workflow: evidence correlation](assets/05-evidence-correlation.png)

**Workflow:** Staff directory → crawler policy → unlinked page → PDF → metadata → username correlation → phishing-risk assessment.

The investigation was performed in an authorized TryHackMe lab. I have kept the exact lab identity answers out of this public write-up so other learners can discover them themselves.

## 3. Foundational understanding: What is OSINT?

OSINT stands for **Open Source Intelligence**. It involves collecting, evaluating and analyzing publicly available information to produce useful intelligence.

Here, “open source” means publicly accessible information, not necessarily open-source software.

For example, a company can legitimately publish an employee directory, a news article and an annual report. Each serves a business purpose. However, an investigator could combine information from these sources to understand an organization's external exposure.

| Public source | What it might reveal |
| --- | --- |
| Staff directory | Names, roles, departments and work contact details |
| Website and sitemap | Publicly listed pages and content structure |
| Public document | Author, creation software, timestamps and other metadata |
| Public professional biography | Responsibilities and published interests |
| Reused username | A possible link between records, requiring verification |

Public information is not automatically a vulnerability. The risk depends on its sensitivity, accessibility, context and how it can be combined with other information.

## 4. Step-by-step practical walkthrough

### Step 1 — Set up the virtual environment

I started the AttackBox and the lab machine. The AttackBox was my investigation workstation, while the lab machine hosted the fictional Gazette website. I used Firefox and Terminal within the AttackBox; both applications ran on the same Linux virtual machine.

![AttackBox and lab server relationship](assets/01-lab-environment.png)

| Component | Purpose |
| --- | --- |
| Physical computer | Opens the TryHackMe room and remote desktop |
| AttackBox | My Linux investigation system |
| Lab machine | Target website and annual report |
| Firefox | Views web resources and downloads files |
| Terminal | Runs Linux commands and ExifTool |

**Why separate machines?** This simulates an investigator accessing a remote system across a network rather than logging into the target's operating system.

<!-- OPTIONAL SCREENSHOT: Add a cropped view of the two machines.
Uncomment after uploading the image:
![AttackBox and target machine](assets/screenshots/01-machine-setup.png)
-->

### Step 2 — Troubleshoot the connection timeout

My first attempt at opening the lab website did not work. Firefox kept trying to connect, and the request eventually timed out.

I noticed that I was still using the previous target IP address, even though the newly deployed lab machine had a different IP address. Updating the destination to the currently assigned address was the key correction.

![Troubleshooting the changed target IP](assets/02-connectivity.png)

| Observation | What I learned |
| --- | --- |
| Old browser destination | `10.49.137.231` |
| Current assigned target | `10.48.161.119` |
| AttackBox IP | `10.48.106.142` |
| Correction | Use the current target IP displayed in the room |

These are historical, temporary lab addresses, not addresses a reader should reuse for a new session.

This also made me revisit dynamic IP allocation. A cloud platform can assign available IP addresses when creating or redeploying virtual machines. DHCP is a common mechanism for dynamic addressing in networks, although I cannot confirm TryHackMe's internal implementation.

For future troubleshooting, I learned that a ping can test ICMP responsiveness and a tool like curl can test HTTP connectivity. I did not need to claim that a failed ping proves a server is down: ICMP can be filtered.

**My takeaway:** Before assuming a website is broken, check whether I am even knocking on the correct door.

<!-- OPTIONAL SCREENSHOT:
![Original browser timeout and updated target IP](assets/screenshots/02-connection-timeout.png)
-->

### Step 3 — Explore the public newspaper website

Once I was using the correct target, I explored the Wareville Gazette and its staff page. The page listed names, job roles and work email information.

This introduced the concept of an **email naming convention** — a consistent pattern organizations may use when assigning email addresses. Understanding such a pattern helps assess what information an organization publicly exposes. An inferred address is not automatically a verified address.

**Why it matters:** The business purpose of a staff directory is legitimate, but combining the directory with other public information can increase the risk of targeted social engineering.

<!-- OPTIONAL SCREENSHOT:
![Fictional Gazette website](assets/screenshots/03-gazette-homepage.png)
-->

### Step 4 — Understand robots.txt and find the unlinked page

I visited the target website's `/robots.txt` resource using the current lab IP address.

A robots.txt file is a text file at the website's root URL path that communicates crawling preferences to compliant automated crawlers.

For example, the following is fictional syntax, not the actual lab clue:

```text
User-agent: *
Disallow: /example-directory/
```

| Directive | Meaning |
| --- | --- |
| `User-agent: *` | Default group for crawlers without a more specifically applicable group |
| `Allow: /` | Permits crawling from the root URL path |
| `Disallow: /example-directory/` | Requests that compliant crawlers avoid this path |
| `Sitemap:` | Points to a sitemap that helps crawlers discover URLs |

I used the Disallow clue in the lab to locate the unlinked page containing the annual report.

![Robots.txt compared with server-side access control](assets/03-robots.png)

**Important security distinction:** robots.txt does not enforce access control. A path can be unlinked or disallowed for crawlers and still remain accessible over HTTP. Nor does Disallow guarantee that its URL stays out of search results.

It's like putting up a “please do not enter” sign instead of installing a lock. The sign is not the security mechanism.

<!-- OPTIONAL SCREENSHOT: Blur the actual answer path if you want to avoid spoilers.
![The lab robots.txt file](assets/screenshots/04-robots.png)
-->

### Step 5 — Download the annual report

The unlinked page contained a PDF named:

```text
WarevilleGazetteAnnualReport2025.pdf
```

I downloaded the report using Firefox inside the AttackBox. The file needed to exist locally before ExifTool could inspect it.

A PDF can carry document content plus additional metadata. Metadata is information about the file itself, such as its author, timestamps and creation software.

**Why it matters:** An organization may carefully review the visible content of a document while overlooking embedded information.

<!-- OPTIONAL SCREENSHOT:
![Annual report downloaded in Firefox](assets/screenshots/05-annual-report.png)
-->

### Step 6 — Find the downloaded file using Linux

This was a very small but memorable Linux lesson. I first typed the directory name in lowercase and received a file-not-found error.

```bash
ls downloads
```

Linux filenames are case-sensitive. I checked my current location and listed the directories to discover the correct spelling.

```bash
pwd
ls
cd Downloads
ls
```

| Command | Why I used it |
| --- | --- |
| `pwd` | Find my current working directory |
| `ls` | List non-hidden files and directories |
| `cd Downloads` | Navigate into the correctly named folder |
| `ls ~/Downloads` | Check the downloaded files from any current directory |

At first, the Downloads directory had no visible files. That meant the report was not yet saved in that location. After downloading it, the file became available for analysis.

I also understood that `~` refers to my logged-in user's home directory, which was `/root` in this AttackBox session.

**Lesson:** Linux is not being difficult. It is simply being very specific. Apparently, one capital letter deserves an entire troubleshooting arc.

<!-- OPTIONAL SCREENSHOT:
![Linux directory navigation and case sensitivity](assets/screenshots/06-linux-navigation.png)
-->

### Step 7 — Extract metadata with ExifTool

I ran the following command from my home directory:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

An equivalent command that works from another directory is:

```bash
exiftool ~/Downloads/WarevilleGazetteAnnualReport2025.pdf
```

ExifTool reads supported file metadata. In my output, I inspected the **Author** field, which contained the fictional author's username. The report also revealed Microsoft Word as both the Creator and Producer, its title, subject, PDF version, and document timestamps.

![PDF metadata investigation flow](assets/04-metadata.png)

| Field | Observed information or significance |
| --- | --- |
| File Type | PDF |
| File Size | 2.4 kB |
| PDF Version | 1.3 |
| Author | Username (redacted to avoid challenge spoilers) |
| Creator / Producer | Microsoft Word |
| Create Date | 14 November 2025, 09:42:17 UTC |
| Title | The Wareville Gazette — Annual Report 2025 |
| Page Count | 1 |

I noticed that the local filesystem timestamps were from my December 2026 lab session, whereas the embedded document creation date was from November 2025. Those are different types of timestamps and should not be treated as the same evidence.

If I need only the author field in future, I can use:

```bash
exiftool -Author ~/Downloads/WarevilleGazetteAnnualReport2025.pdf
```

**Important:** Metadata may be absent, inaccurate or intentionally altered. It is a clue, not definitive proof of authorship.

<!-- OPTIONAL SCREENSHOT: Crop the terminal output and blur the Author value before posting.
![ExifTool metadata output](assets/screenshots/07-exiftool-output.png)
-->

### Step 8 — Correlate the evidence and answer the questions

The username in the PDF was not the complete answer. I needed to understand who it referred to within the fictional Gazette investigation. I compared the lab's available staff information with the username and identified the corresponding fictional employee.

This is **information correlation**: connecting evidence from more than one source to reach a better-supported conclusion.

All three practical questions were accepted. The final informational task required only a confirmation click.

![Connecting the public clues](assets/05-evidence-correlation.png)

The challenge mentions username-search tools such as Sherlock and WhatsMyName. I learned about them conceptually, but I did not need to use them in this walkthrough. A shared username alone does not establish that two accounts belong to the same person.

<!-- OPTIONAL SCREENSHOT: Redact all answer values before publishing.
![TryHackMe practical questions accepted](assets/screenshots/08-completion.png)
-->

## 5. My curiosity took me beyond the lab: the real TryHackMe robots.txt

Instead of stopping at the lab exercise, I wondered whether a real website's robots.txt would look the same. I read the public robots.txt at TryHackMe's website.

Interestingly, the configuration I observed contained numerous `Allow: /` entries and no Disallow directives. The groups covered traditional search engines, AI-related agents, social preview agents, and SEO/audit crawlers. It also advertised a sitemap.

This was a useful reminder that a training lab is designed to teach a specific weakness; a real website can have a completely different configuration.

| Concept | What I understood |
| --- | --- |
| Web crawler | An automated client that discovers or fetches web content |
| robots.txt | Crawling preferences, not authentication |
| sitemap.xml | A machine-readable list or index to help content discovery |
| SEO | Search Engine Optimization |
| GEO | In this context, likely Generative Engine Optimization |
| GPTBot | Training-related crawling |
| OAI-SearchBot | Search-related crawling |
| ChatGPT-User | Certain user-initiated page visits, not automatic crawling |

The GEO heading suggests an interest in making public content discoverable across search and AI systems; this is my interpretation, not confirmed knowledge of the company's internal strategy.

**Why this connects to cybersecurity:** Organizations need to distinguish public visibility preferences from actual data protection. Allowing a crawler does not bypass authentication, and merely asking a crawler not to visit a page does not secure that page.

I only inspected the public policy file on the real website. The security investigation itself was limited to the authorized fictional lab.

## 6. Attacker perspective vs. defensive controls

The goal here was to understand the risks, not carry out phishing or access real accounts.

| Exposure or attacker technique | Possible risk | Defensive control / mitigation |
| --- | --- | --- |
| Public staff names and roles | Targeted social engineering | Review necessary disclosures; educate employees on targeted phishing |
| Predictable email naming convention | Easier inference of work contact details | Strong email security, awareness and verification procedures; review directory exposure |
| Unlinked sensitive URL or crawler rule | Information exposure if access controls are missing | Enforce server-side authentication and authorization; remove or protect sensitive resources |
| Embedded PDF metadata | Unintended disclosure of usernames and document details | Sanitize metadata before publishing; verify the final exported file |
| Username reuse | Correlation of identities across contexts | Separate work and personal handles where appropriate; minimize unnecessary public account links |
| Personalized email pretext | Spear phishing and credential-theft risk | Train staff, verify unusual requests out of band; use phishing-resistant MFA |
| Sender-domain spoofing | Impersonation of trusted organizations | SPF, DKIM and DMARC as part of layered email protection; these do not stop all phishing |
| Unwanted automated traffic | Scraping, resource consumption or data collection | Review bot policy, rate limiting and appropriate monitoring |
| Public exposure over time | Accumulating privacy and organizational risk | Periodic external exposure review, publication policy and documented remediation |

![Defensive control lifecycle](assets/06-defensive-controls.png)

A defender should first identify what is exposed, understand whether it is genuinely sensitive, decide how to reduce risk, assign remediation ownership, and validate the improvement.

## 7. Connecting Day 3 phishing to Day 5 OSINT

Day 3 taught me how phishing can use trust, urgency and impersonation to influence decisions. Day 5 showed me where context for such a message can come from.

**Conceptual sequence:** Public information → reconnaissance → verified context → possible personalized phishing → defensive prevention and detection.

| Day | What I learned | Connection |
| --- | --- | --- |
| Day 1 | Operating system and user fundamentals | Understand systems and accounts |
| Day 2 | Password security | Understand risks if credentials are compromised |
| Day 3 | Phishing and social engineering | Recognize manipulation and email threats |
| Day 4 | Linux reconnaissance | Use terminal commands to examine systems and files |
| Day 5 | OSINT and metadata | Understand how public exposure can supply context |

Not every attack follows the same path, but this example made the relationship between these concepts much clearer to me.

## 8. How my Security+ preparation connects

| Practical learning | Security+ SY0-701 connection |
| --- | --- |
| Public information collection | Threat reconnaissance and information gathering |
| Personalized phishing scenario | Social engineering and spear phishing |
| robots.txt and unlinked content | Security through obscurity vs. enforced access control |
| Document metadata analysis | Information disclosure and data protection |
| Network timeout and IP change | Networking and availability troubleshooting fundamentals |
| Publication review and sanitization | Data handling and security controls |
| Exposure analysis | Risk identification and mitigation |
| Monitoring suspicious automation | Security operations and monitoring |
| Reviewing crawler preferences | Security governance and AI-related data-use questions |

The certification gave me the vocabulary. The lab showed me where that vocabulary appears in actual work.

## 9. How my SAP BW experience helps me understand OSINT

One thing I appreciated about this challenge is that I could connect it with the work I already do in SAP BW.

When a process chain fails, I do not normally jump straight to a conclusion. I check which step failed, examine the relevant logs, trace the source and target, verify timestamps, and correlate evidence before deciding the next action.

That same investigative mindset helped me with this lab.

![Connecting SAP BW support and cybersecurity investigations](assets/07-sap-bw-connection.png)

| SAP BW experience | OSINT / cybersecurity equivalent |
| --- | --- |
| Process chain monitoring | Examine a sequence of events and isolate relevant evidence |
| Checking failed data-load requests | Identify and investigate unusual results |
| Source-to-target tracing | Follow information across public sources and files |
| Technical-field and table-usage analysis | Understand data context and possible exposure |
| Checking request IDs and timestamps | Distinguish reliable identifiers and evidence timeframes |
| Authorization-related support | Understand why permissions, not obscurity, protect resources |
| Data governance documentation | Record information exposure and publication controls |
| Incident coordination | Communicate findings, impact and next steps |
| Report reliability and validation | Verify findings before making a conclusion |

These are transferable skills, not a claim that SAP BW production support and OSINT are the same job.

This is encouraging because my existing experience is not wasted as I transition into cybersecurity. I already have a foundation in investigating operational issues, validating information, documenting findings and coordinating resolutions.

## 10. Quick revision notes

### Key concepts in five seconds

| Term | Memory hook |
| --- | --- |
| OSINT | Public information + analysis = intelligence |
| Reconnaissance | Understand the environment before assessing risk |
| robots.txt | Instructions for crawlers, not a lock |
| sitemap.xml | A map for content discovery |
| Metadata | Information describing a file |
| ExifTool | Reads file metadata |
| Identity correlation | Connect and cross-check clues |
| Spear phishing | A targeted phishing attempt |
| DHCP | A common method of automatically assigning network configuration |
| Authorization | Determines what an authenticated identity can access |
| SEO / GEO | Visibility in search / generative AI experiences |

### Commands to remember

| Command | Purpose |
| --- | --- |
| `pwd` | Current working directory |
| `ls` | List visible files and directories |
| `cd Downloads` | Enter Downloads |
| `ls ~/Downloads` | Inspect Downloads from any directory |
| `exiftool <file>` | Read metadata |
| `exiftool -Author <file>` | Extract the Author field |

### Interview questions I can now answer

**Q: Is robots.txt a security control?**  
No. It communicates crawling preferences. Actual protection requires access enforcement on the server.

**Q: What is the difference between passive and active reconnaissance?**  
Passive reconnaissance collects information without directly interacting with target systems. Active reconnaissance involves direct interaction. Requesting a page from a target website produces HTTP traffic and may be logged.

**Q: How can metadata become a security risk?**  
A publicly shared file may contain embedded information not intended for disclosure. Even non-secret fields can become valuable when combined with other clues.

**Q: What can defenders do about document metadata exposure?**  
Inspect files before publication, remove unnecessary metadata, verify the exported file, protect confidential resources, and train publishers on data handling.

**Q: What is the difference between OSINT and social engineering?**  
OSINT collects and analyzes publicly available information. Social engineering attempts to manipulate people. Information gained through OSINT can help an attacker personalize a social engineering attempt.

**Q: How did I troubleshoot the timeout?**  
I compared the browser's destination IP with the currently assigned target IP, identified the discrepancy and retried using the correct address.

## 11. Practical portfolio idea

I can extend these learnings into a small authorized **Public Information Exposure and AI Crawler Policy Review** project.

The deliverables could include:

- A documented review of a fictional or personally owned website.
- A public-file and metadata inventory.
- A crawler policy and sitemap review.
- A risk register with exposure, potential impact, control and owner.
- Evidence of remediation and retesting.
- A concise executive summary.

This would combine my SAP BW analytical experience with my interest in cybersecurity, especially GRC, vulnerability management and security governance. With sufficient experience and authorization, similar scoped assessments could also be a professional service.

## 12. Final reflection

This challenge reminded me that cybersecurity is not always about running sophisticated tools or finding a vulnerability that has a CVE attached to it. Sometimes it is about observing, asking better questions, connecting information and understanding what an organization unintentionally reveals.

I started by struggling with a website timeout and ended by extracting digital evidence from a PDF. I also explored the real website's public crawler policy just because I was curious.

The biggest takeaway for me was not simply getting the answers accepted. It was realizing how yesterday's Linux commands, Day 3's phishing concepts and my Security+ knowledge all fit together.

> Public information is not always sensitive in isolation. Its risk can emerge when context is added.

One day, one challenge, and a few more dots connected.

---

### References and further reading

- [Robots Exclusion Protocol — RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html)
- [Google Search Central — Introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [OpenAI — Overview of crawlers](https://developers.openai.com/api/docs/bots)
- [ExifTool — Documentation](https://exiftool.org/)

*This write-up documents my learning in an authorized training environment. Exact lab identity answers are omitted to avoid spoiling the exercise. All fictional scenario details belong to the TryHackMe challenge; diagrams and explanations reflect my learning notes.*
