# Behind Every Door: How I Found a Hidden Admin Panel with Gobuster

**TryHackMe Advent of Cyber 2026 | Day 8 — Behind Every Door**  
*My beginner-friendly walkthrough of directory brute forcing, exposed configuration files, and why an unlisted page is not the same as a secure page.*

> A website can have doors you cannot see from the homepage. That does not mean those doors are locked.

**A quick note:** This walkthrough documents an **authorized TryHackMe lab**, not a real-world target. The private IP addresses belonged to temporary lab machines and can change between sessions. I've hidden the lab password and flag in the published screenshots; the challenge answers are in a collapsible section near the end for readers who want spoilers.

---

## 1. Why I started exploring the Red Team side

After studying CompTIA Security+, I wanted to move beyond definitions and see how cybersecurity concepts actually work. Knowing what *reconnaissance*, *security misconfiguration*, or *access control* means is useful. But I wanted to know what those things look like when I'm sitting in front of a terminal with an unfamiliar system.

That's why I started exploring TryHackMe's **Advent of Cyber** challenges, beginning with the **Snow Trail warm-up**. The warm-up helped me get comfortable with the idea of following clues and investigating systems instead of jumping straight to conclusions. The rooms that followed have been giving me different pieces of the bigger cybersecurity picture.

I'm not claiming Red Teaming is definitely my career path. I'm still exploring what genuinely interests me. But learning to think like an attacker is helping me ask a better question as a defender: **What could someone discover or misuse that the system owner has overlooked?**

This day's lab gave me a very practical answer to that question.

## 2. Today's challenge at a glance

| Item | What I worked on |
| --- | --- |
| Room | **Behind Every Door** — Advent of Cyber 2026, Day 8 |
| Story | Help McSkidy investigate the Wareville Gazette before the GET Bandits do |
| Main technique | **Directory brute forcing / web content enumeration** |
| Tool | **Gobuster**, using a wordlist |
| Other tools | Firefox, `ping`, and `curl` |
| Objective | Find an unlinked admin panel, identify a publicly accessible configuration file, and complete the lab login |
| Main security lesson | **Hidden is not the same as protected** |

### The story, in simple words

The Wareville Gazette looks like an ordinary newspaper website. There are articles, a search bar, and navigation links. There's no visible **Admin Login** button.

But someone needs to publish those articles. That suggests a staff interface exists somewhere, even if normal visitors are not given a link to it. McSkidy wants us to find that hidden path before the GET Bandits do.

My job was to investigate the **authorized lab website** and see what was hiding behind the homepage.

## 3. The basics I needed before touching the tool

### What is a web path?

When I open a website, I usually see a page in the browser. But its URL can point to different resources:

```text
http://example.test/              -> public homepage
http://example.test/about         -> about page or route
http://example.test/admin         -> possible admin route
http://example.test/backup        -> possible backup resource
```

A path doesn't always represent a literal folder on the server. Modern applications can map URLs to routes handled by application code. For this beginner lab, thinking of paths as **doors in a hallway** makes the idea easy to remember.

Some doors are linked from the homepage. Others aren't. An unlinked door can still respond when somebody requests its address directly.

### So, what is directory brute forcing?

**Directory brute forcing** is a web enumeration technique where a tool tries many possible URL paths, usually using a list of common directory or file names, and examines the web server's responses.

Imagine guessing `admin`, `staff`, `login`, `backup` and a few thousand more names by hand. My patience would have resigned before the scan finished. Gobuster automates those guesses.

This lab uses a **dictionary/wordlist approach**: the guesses come from a prepared list. That differs from *pure brute force*, which systematically tries every combination within a defined search space. In everyday cybersecurity language, both may be described as brute forcing, but the mechanism matters.

![How Gobuster uses a wordlist and HTTP requests](assets/03_gobuster_wordlist_flow.png)

**Key distinction:** Gobuster discovers possible resources. It does **not** automatically bypass authentication or grant admin privileges.

## 4. Two machines, two jobs

Before starting, I needed to understand which machine was which.

![AttackBox and target architecture](assets/01_lab_architecture.png)

- **AttackBox:** The Linux environment where I opened Firefox and ran the commands.
- **Lab/target machine:** The separate machine hosting the Wareville Gazette website.

The commands run **from the AttackBox against the target**. Mixing up those two IP addresses would mean scanning the wrong machine.

In my successful session, the AttackBox IP was `10.49.110.24`, and the target was `10.49.189.197`. These were temporary private lab addresses, not public websites.

## 5. Plot twist: my first problem wasn't Gobuster. It was connectivity.

I first tried opening the target at `http://10.48.141.138`, but Firefox displayed **“The connection has timed out.”**

![Firefox unable to load the original target IP](assets/screenshot_01_browser_timeout.png)

Instead of assuming the tool was broken, I checked the connection step by step.

### Check 1 — Does the target answer ping?

```bash
ping -c 4 10.48.141.138
```

I got **4 packets transmitted, 0 received — 100% packet loss**.

`ping` sends **ICMP echo requests**. No replies can indicate a connectivity problem, but a server can also block ICMP, so a failed ping alone doesn't prove that a website is down.

### Check 2 — Can I connect to the web service?

```bash
curl -I --connect-timeout 10 http://10.48.141.138
```

This time, `curl` also timed out while trying to connect to **TCP port 80**, the usual port for HTTP. That gave me another useful clue: I wasn't getting an HTTP connection to this address.

![The ping and curl troubleshooting output](assets/screenshot_02_ping_curl_timeout.png)

### What fixed it?

I restarted the **lab target machine** from TryHackMe, *not* the AttackBox. The target was assigned a new IP address: `10.49.189.197`.

![New target IP after restarting the lab machine](assets/screenshot_03_target_ip_restarted.png)

After that, Gobuster successfully reached the server and completed the scan. I don't know whether the original problem was an unresponsive target or a temporary lab-network issue, so I won't claim a root cause that I didn't verify.

![Troubleshooting decision flow](assets/02_connectivity_troubleshooting.png)

**What this taught me:** Before blaming an application or a security tool, confirm that the target address and the relevant service are reachable. This is as much an analyst habit as a penetration-testing habit.

## 6. Step 1 — Find the hidden admin panel with Gobuster

Once the target was reachable, I ran this command in the **AttackBox terminal**:

```bash
gobuster dir -u http://10.49.189.197 -w /usr/share/wordlists/dirb/common.txt
```

### What every piece means

| Command part | Plain-English meaning |
| --- | --- |
| `gobuster` | Start the Gobuster tool |
| `dir` | Use web directory/file discovery mode |
| `-u` | Specify the target URL |
| `http://10.49.189.197` | The target website in *my* temporary lab session |
| `-w` | Tell Gobuster which wordlist to read |
| `/usr/share/wordlists/dirb/common.txt` | A local file containing common directory and file names |

The wordlist was on the **AttackBox**. Gobuster read the names, sent HTTP requests to the **target web server**, and reported the interesting responses.

### My first scan results

```text
/.hta           (Status: 403)
/.htpasswd      (Status: 403)
/admin          (Status: 301) [--> http://10.49.189.197/admin/]
/.htaccess      (Status: 403)
/index.html     (Status: 200)
/server-status  (Status: 403)
Finished
```

![First Gobuster scan finding the admin path](assets/screenshot_04_first_gobuster_scan.png)

The result that caught my attention was:

```text
/admin (Status: 301) [--> http://10.49.189.197/admin/]
```

**301 means a permanent redirect.** The server was telling my browser to use `/admin/`. I opened that address in Firefox and reached the **staff login page**.

So, I'd found the *door*. But a login form still needed credentials. Finding `/admin` alone didn't mean I could log in.

### Quick reminder: HTTP responses

![HTTP codes and what they mean](assets/04_http_status_codes.png)

| Status | Simple meaning | Why I cared |
| --- | --- | --- |
| `200 OK` | The server returned a successful response | Could be an accessible resource; inspect the content |
| `301 Moved Permanently` | The requested URL redirects | Follow the redirect to the destination |
| `403 Forbidden` | The server refuses access | It doesn't prove the resource is absent |
| `404 Not Found` | No matching resource was reported | Usually filtered from Gobuster's default results |

A little technical caution: a `200` response **by itself** doesn't guarantee that a useful resource exists. Some websites send custom error content with status 200. In this challenge, I confirmed the actual pages and file contents in Firefox.

## 7. Step 2 — Why I had to scan a second time

I now knew the staff login page existed, but the challenge asked me to find an **exposed configuration file** that might contain credentials.

My first scan used common names from the wordlist. The next scan also tried names with the `.env` extension.

```bash
gobuster dir -u http://10.49.189.197 -w /usr/share/wordlists/dirb/common.txt -x env
```

The important addition was **`-x env`**.

That option tells Gobuster to test extra filenames ending in `.env`, such as `config.env`, in addition to its normal attempts. It does *not* open or search inside files; it expands the names being requested.

![How adding the .env extension changes the scan](assets/05_extension_scanning.png)

This time I found:

```text
/config.env  (Status: 200) [Size: 76]
```

![The second Gobuster scan finding config.env](assets/screenshot_05_env_extension_scan.png)

This was the turning point in the challenge.

### Why is an `.env` file important?

Applications often use environment variables or configuration files for settings. Depending on the application, these may include database connection details, API keys, or application credentials.

A configuration file **should not be exposed to unauthenticated visitors** when it contains secrets. This lab's `config.env` file was accessible directly through the web server.

I visited:

```text
http://10.49.189.197/config.env
```

The browser showed configuration values, including:

```ini
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=[lab password hidden here]
```

![Publicly readable lab configuration file, with the password masked](assets/screenshot_06_exposed_config.png)

That is **sensitive information disclosure caused by a security misconfiguration**. The problem wasn't that Gobuster was clever. The problem was that a file containing an administrative credential was available without a login.

## 8. Step 3 — Log in and capture the flag

Using the credentials revealed by the **authorized training lab**, I returned to:

```text
http://10.49.189.197/admin/
```

I entered the `CMS_USERNAME` and `CMS_PASSWORD` values from the file. The login succeeded, and I reached the Wareville Gazette staff dashboard. The page displayed the lab's **`THM{...}` flag**.

![Successfully logged-in staff dashboard, with flag hidden to avoid spoiling the room](assets/screenshot_07_admin_dashboard.png)

I had now followed the sequence from **unlinked admin path → exposed credentials → successful admin login → captured flag**.

The challenge's illustrated story also refers to investigating a draft article. My screenshots confirm the dashboard and flag; they don't show me opening a draft article, so I'm not adding that as a step I performed.

### The full investigation in one picture

![Actual lab chain from the homepage to captured flag](assets/06_end_to_end_attack_chain.png)

The part I want to remember is this: **an unlinked admin page is not automatically a vulnerability; exposing the password that protects it is the serious failure here.**

## 9. Attacker perspective vs defender controls

This is the table I find most useful when I'm trying to connect an attack technique to actual security work.

| What someone could discover or do | What could go wrong | What a defender should put in place |
| --- | --- | --- |
| Guess an unlinked `/admin` path | Staff interface becomes discoverable | Strong server-side authentication and authorization; never treat an unlisted URL as protection |
| Send thousands of path requests | Enumeration of the external attack surface | Web access logging, anomaly detection, appropriate rate limits and WAF rules |
| Request `/config.env` over HTTP | Sensitive application settings are disclosed | Keep secret-bearing files outside the public web root; enforce server rules that deny access to sensitive paths |
| Read an admin password from the file | Valid credentials become available to an unauthorized party | Secret management, secure deployment checks, credential rotation after exposure |
| Use leaked credentials to log in | Potential privileged or unauthorized access | MFA where supported, least privilege, authentication monitoring, and credential revocation |
| Find legacy files or unused endpoints | Forgotten assets increase exposure | Asset inventory, cleanup, secure configuration reviews and regular assessments |
| Browse an HTTP-only login page | Credentials may be exposed in transit on an untrusted network | HTTPS/TLS for production authentication traffic; this is a **separate** issue from the `.env` exposure |

A **403 Forbidden** response on `.htaccess` or `.htpasswd` was a useful sign that the server denied those requests. But it didn't protect the different file, `config.env`, which returned **200 OK**.

### If I were on the defending side, what might I look for?

Although I didn't inspect server logs in this room, a defender might look for patterns such as:

- Many unusual `GET` requests to different paths in a short period.
- Requests for names such as `.env`, `backup`, or `admin`.
- An HTTP 200 response for a sensitive configuration-file path.
- Authentication activity following suspicious resource discovery.

The **SOC flow below is a proposed defensive workflow**, not something I actually executed in the lab.

![Hypothetical defender investigation and response flow](assets/07_defender_soc_flow.png)

The immediate fix in a real incident wouldn't be just “block Gobuster.” It would be to **remove public access to the file, rotate exposed credentials, check whether they were used, and verify the remediation**. Blocking enumeration alone does not repair a publicly accessible secret.

## 10. How my SAP BW experience helped me connect the dots

This challenge also made more sense when I connected it to the troubleshooting and access-related issues I've encountered in SAP BW production support.

In SAP BW, I have worked with monitoring data loads and process chains, investigating failures, supporting reporting availability, and handling or escalating authorization-related issues. That's not the same as doing web application security, but the underlying reasoning feels familiar: **what is accessible, who is allowed to access it, and what evidence explains a failure?**

![Web security and SAP BW: shared access-control principle](assets/08_sap_bw_connection.png)

| Web lab concept | SAP BW parallel | What I can carry into cybersecurity |
| --- | --- | --- |
| An `/admin` URL isn't linked on the homepage | A BW report not appearing in a user's usual menu does not, by itself, prove it is protected | **Hiding access paths is not authorization** |
| Admin login requires credentials | BW transactions and reports depend on SAP authentication and appropriate authorizations | Separate **identity verification** from **permission to perform an action** |
| A public `.env` file leaks credentials | Credentials in accessible scripts, exports, or configuration artifacts would create an exposure risk in an enterprise environment | Protect secrets regardless of application type |
| Gobuster returns HTTP statuses | BW support involves interpreting process statuses, job results and authorization failures | Investigate the **specific signal**, instead of guessing from symptoms |
| Repeated requests can be examined in web logs | Process-chain monitoring and operational investigations rely on system evidence | Build an evidence-first troubleshooting mindset |

**Important:** These are conceptual parallels. SAP BW has its own components, authorization model, and logging tools; a BW query is not implemented exactly like a simple web directory.

What carries over is my habit of asking: *What failed? At which component? What proof do I have? And is the expected access actually permitted?*

## 11. Where this connects to CompTIA Security+ SY0-701

This room linked several topics I'd previously learned separately:

| Security+ concept family | Where I saw it in this lab |
| --- | --- |
| **Reconnaissance and enumeration** | Discovering unlinked web content with Gobuster |
| **Attack surface** | Public routes and files that could be requested from a web browser |
| **Security misconfiguration** | Sensitive configuration data made publicly accessible |
| **Information disclosure** | The web server returned secret-bearing file contents |
| **Authentication vs authorization** | A login page requires authentication; successful authentication then grants the account's configured access |
| **Credential compromise** | A password was disclosed in a configuration file instead of being guessed |
| **Least privilege and defense in depth** | Protect sensitive interfaces even if they are unlinked; restrict credential scope |
| **Logging, monitoring and incident response** | Potentially detect probing and investigate whether disclosed credentials were used |

One exam trap worth remembering: **“Found an admin page”** is not equivalent to **“bypassed authentication.”** In this lab, the administrative login worked because a separate configuration exposure disclosed valid credentials.

## 12. What this lab changed in my understanding

Before this exercise, “directory brute forcing” sounded like a complicated hacking term. Now I can picture it as a tool systematically checking a list of possible doors and observing how the server responds.

I also learned that a successful security investigation isn't always a straight line. I began with a browser timeout, then used `ping` and `curl`, restarted the lab target, checked its new IP, ran one scan to find the admin path, and ran a second scan to find the `.env` file.

And the irony wasn't lost on me: **the login page had a password, but the website gave away the password in another page.**

The bigger lesson for me is that cybersecurity isn't only about knowing tools. It's about connecting what a tool reveals to the underlying design mistake and then asking how that mistake could be prevented.

### How I'd explain it naturally in an interview

> “In one of my TryHackMe Advent of Cyber labs, I worked on a newspaper website that didn't show any admin link. I used Gobuster with a wordlist to discover the hidden admin route. Then I ran another scan with the `.env` extension and found a publicly accessible configuration file containing admin credentials. Using those lab credentials, I logged into the dashboard and captured the challenge flag. What stood out to me was that finding the admin page wasn't the real vulnerability — exposing the credentials was. It helped me connect enumeration, misconfiguration, credential disclosure and access control in one practical example.”

I can also explain the troubleshooting part: the initial target didn't respond to HTTP, so I checked connectivity, restarted the lab machine, identified its new IP and only then proceeded with enumeration.

## 13. My quick revision notes

### The entire challenge in seven lines

```text
Normal newspaper homepage
   ↓
Unlinked admin path discovered: /admin
   ↓
Admin login exists, but a password is needed
   ↓
Gobuster extension scan finds /config.env
   ↓
Publicly readable configuration discloses a lab credential
   ↓
Login succeeds on the admin panel
   ↓
Flag captured; root issue = exposed secrets / misconfiguration
```

### Command cheat sheet

> Replace the old lab IP with the **current target machine IP** in your own room. The addresses below document my session only.

```bash
# ICMP reachability check
ping -c 4 10.48.141.138

# HTTP connectivity check (my original target timed out)
curl -I --connect-timeout 10 http://10.48.141.138

# First scan: common paths
gobuster dir -u http://10.49.189.197 -w /usr/share/wordlists/dirb/common.txt

# Second scan: also try .env files
gobuster dir -u http://10.49.189.197 -w /usr/share/wordlists/dirb/common.txt -x env
```

| Remember this | Instant recall |
| --- | --- |
| `gobuster dir` | Find possible web paths |
| `-u` | **Where** to test |
| `-w` | **What names** to try |
| `-x env` | Also try `.env` filenames |
| `200` | Successful HTTP response; inspect contents |
| `301` | Redirect to another path |
| `403` | Server refuses access |
| `404` | Not found |
| `ping` | Checks for ICMP replies, not web application health |
| `curl` | Can test HTTP connectivity and responses |
| Core risk | **An exposed secret can defeat an otherwise protected login** |

### Three questions I'd ask myself before moving to the next room

1. Why isn't hiding an admin page an effective security control?
2. Why did `-x env` reveal something the first scan missed?
3. If I were the defender, what would I fix first after discovering public admin credentials?

<details>
<summary><strong>Lab-only spoilers: my captured answers</strong></summary>

- Hidden admin path: `/admin`
- Lab username: `admin`
- Password shown in the intentionally vulnerable lab configuration: `Gazette2026!`
- Flag: `THM{WEBSITE_HACKED001}`

These are **training-only** values, not real-world credentials.

</details>

---

## Final takeaway

**I didn't “hack” the website by guessing its password. I discovered an unlinked page, then found a configuration mistake that exposed the password protecting it.**

That's the connection I want to carry into future labs: *understand the system, follow the evidence, identify the real weakness, and think about how a defender would prevent it.*

**Learning source:** TryHackMe — *Advent of Cyber 2026*, Day 8, **Behind Every Door**. Screenshots are from my authorized lab session. The flowcharts are my own explanatory diagrams. No Mermaid diagrams are used, so the images should render as ordinary PNG files on GitHub.
