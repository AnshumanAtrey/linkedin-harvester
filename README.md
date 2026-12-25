# LinkedIn Profile Finder - Email to LinkedIn URL Lookup

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LinkedIn%20Profile%20Finder&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Flinkedin-harvester) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [LinkedIn Profile Finder - Email to LinkedIn URL Lookup](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/linkedin-harvester` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

Turn an email address into the person's public LinkedIn profile, with a confidence score on every match and the details on the profile. Paste one email or a whole list and get back a clean table of LinkedIn URLs, headlines and public profile details for your CRM, outreach or recruiting pipeline. **No LinkedIn login, no cookies, nothing tied to your account.**

Use it as a reverse email lookup, an email to LinkedIn API or a lead enrichment step from the Apify Console, the Apify API, Python, JavaScript, n8n, Make or an AI agent, and export the rows as JSON, CSV or Excel. Available as an [Apify Actor](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access). $0.005 per email checked plus $0.02 per confident match. Works with no API keys: Google search is built in. Free Brave Search and Groq keys are optional extras.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LinkedIn%20Profile%20Finder&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Flinkedin-harvester) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=linkedin-harvester&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9saW5rZWRpbi1oYXJ2ZXN0ZXIifQ%3D%3D) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=linkedin-harvester&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9saW5rZWRpbi1oYXJ2ZXN0ZXIifQ%3D%3D) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=linkedin-harvester&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Flinkedin-harvester%22%7D)

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install linkedin-harvester --marketplace AnshumanAtrey/linkedin-harvester` (the tool plus a skill with the plan below), or `claude mcp add --transport http linkedin-harvester "https://mcp.apify.com?tools=anshumanatrey/linkedin-harvester"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add linkedin-harvester --url "https://mcp.apify.com?tools=anshumanatrey/linkedin-harvester"`, then `codex mcp login linkedin-harvester`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"linkedin-harvester","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/linkedin-harvester"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/linkedin-harvester`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/linkedin-harvester` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/linkedin-harvester`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/linkedin-harvester` by its ID

**[3] → Paste this prompt**:

```text
Find the LinkedIn profile behind an email with LinkedIn Profile Finder (anshumanatrey/linkedin-harvester).
1. Ask me for the email addresses, and confirm the list.
2. Run ONE lookup with all the emails together. No test runs, no repeats.
3. Fetch every result the run returns and show them all: for each email, the LinkedIn URL, name, headline and how sure the match is.
```

Pay per event.

✅ Every row shows its evidence · ✅ A miss is a clean miss · ✅ Possible matches are free · ✅ No data broker behind it

| Actor | Users, 30 days | Price |
|---|---|---|
| oday/mawsool-email-linkedin-lookup | 166 | $0.002 per email looked up |
| neuralverge/neuralverge-email-enrichment | 96 | $0.01 per result row |
| b2bsearch/reverse-email-lookup | 37 | $0.0032 per person found, $0.008 with full details |
| b2bsearch/email-to-linkedin | 32 | $0.0032 per profile found, misses free |
| enrich-crm/enrich-crm-reverse-email | 30 | $0.03 per enrichment result |
| This actor | 9 | $0.005 per email checked, $0.02 per confident match, $0.01 per run |

[Full comparison of 5 actors, and where others are cheaper ↓](#how-does-the-price-compare-with-other-email-to-linkedin-finders)

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/linkedin-harvester/issues/open?fpr=free-access) → we reply within hours.

## What does it do?

- **Email in, best-match LinkedIn URL out**, with the person's name, their headline and a 0 to 100% confidence score on every row, so you know which matches to trust.
- **The profile is read for you.** A match comes with what is public about the person, such as company, place, followers, job title, school, websites, languages and certifications. No LinkedIn login, no key, no extra charge. How much there is depends on the person: [what comes with a match](#what-details-come-with-a-match).
- **Google search built in.** The name and company behind an email are searched on Google for the matching LinkedIn profile. No search key, no AI key.
- **Bulk or one-off.** A single address or thousands, one result row each, in the order of your list.
- **Pay for results.** Half a cent per email checked; the match fee applies only when a URL clears your confidence gate.
- **Public information only.** Google results, public LinkedIn pages, GitHub commit authors, Gravatar, PGP keyservers and the company's own website. No data broker, no private database.
- **Account-safe.** It never logs into LinkedIn or touches your session, so there is nothing to get flagged. Profiles are opened the way a visitor without an account sees them.

## How is it different from other email to LinkedIn finders?

- **Every row shows its evidence.** The confidence score comes with the reason for it: the Google result that matched, and whether the name, the company or the profile's own address agrees with the email. A match can be checked instead of taken on trust.
- **A miss is a clean miss.** Role mailboxes (info@, support@, sales@) are skipped, and an address with no candidate returns `found: false` rather than a confident guess. We tried 22 invented people at real companies: none got a confident match.
- **Possible matches are free.** Rows below your gate come back with their score and no match fee, for you to verify.
- **No data broker behind it.** Every email is looked up live on every run, so nothing comes from a purchased database.

## When should I use it?

- **Sales and growth:** enrich inbound leads and sign-ups with the right LinkedIn profile before you reach out.
- **Recruiting:** turn a list of candidate emails into LinkedIn profiles.
- **RevOps and CRM:** clean, verify and backfill contact records at scale.
- **Founders and operators:** see who actually emailed you.

## How much does it cost to find a LinkedIn profile from an email?

Pay per event. Platform compute is included in the prices.

| Event | Price | When it is charged |
|---|---|---|
| Run start | $0.01 | Once per run |
| Email checked | $0.005 | Once per email, found or not |
| Confident match | $0.02 | Only when a URL clears your confidence gate (80% by default). The profile details are included |

On paid Apify plans the email and match fees are 10% less on Scale ($0.0045 and $0.018) and 20% less on Business and above ($0.004 and $0.016). The run start fee is the same on every plan.

| Job (Free and Starter price) | Cost |
|---|---|
| The 5 emails below (3 confident matches) | $0.095 |
| 1 email, confident match | $0.035 |
| 100 emails, 30 confident matches | $1.11 |
| 1,000 emails, 250 confident matches | $10.01 |

A run stops at its spending limit: an email is looked up only while the limit can still pay for it and a confident match, and a limit that cannot pay for one email ends with nothing looked up or charged.

## How does the price compare with other email to LinkedIn finders?

Actors on the Apify Store that turn an email into a LinkedIn profile, found by searching "email to linkedin", "linkedin profile finder email" and "reverse email lookup linkedin" on 2026-10-30, with 30 or more users in the last 30 days, ordered by users. Free-plan prices from each listing.

| Actor | Users, 30 days | Price |
|---|---|---|
| oday/mawsool-email-linkedin-lookup | 166 | $0.002 per email looked up |
| neuralverge/neuralverge-email-enrichment | 96 | $0.01 per result row |
| b2bsearch/reverse-email-lookup | 37 | $0.0032 per person found, $0.008 with full details |
| b2bsearch/email-to-linkedin | 32 | $0.0032 per profile found, misses free |
| enrich-crm/enrich-crm-reverse-email | 30 | $0.03 per enrichment result |
| This actor | 9 | $0.005 per email checked, $0.02 per confident match, $0.01 per run |

Where others are cheaper: oday's lookup costs less per email, and b2bsearch's two actors charge less per found profile and nothing for misses. This actor costs more per match because a match is charged only above your confidence gate and arrives with its evidence; compare on a sample of your own list.

## Which inputs does it take?

Only the emails are needed; every other field has a working default.

| Field | Required | What it does |
|---|---|---|
| Email address (`email`) | One of the two | A single address for a quick one-off, such as jane.doe@stripe.com |
| Emails to look up (`emails`) | One of the two | One email per row, or several separated by commas. Role mailboxes like info@ are skipped |
| Match needed (`minConfidencePct`) | No | The confidence gate, 80 by default. Only matches at or above it are charged as confident |
| Check public profiles (`deepEnrich`) | No | On by default. Also looks the address up on GitHub, Gravatar and PGP keyservers, and checks its handle on 8 platforms. A full name or a LinkedIn link found there makes a match surer |
| AI assistance (`aiMode`) | No | Works only with your own Groq key; without one, every choice gives the same result. `regex` (no AI), `balanced` (default: AI when unsure) or `full` (AI on every match) |
| Read the profile (`scrapeProfiles`) | No | On by default. Adds the public details of the person to every match: see [what comes with a match](#what-details-come-with-a-match). Turn it off to get only the URL, the name and the headline |
| Run mode (`runMode`) | No | `incremental` (default, free sources only) or `backfill` (also the paid Findymail fallback for misses) |
| Groq API key (`groqApiKey`) | No | Your own free key for the AI steps above |
| Brave Search API key (`braveApiKey`) | No | Not needed, Google search is built in. With your own free Brave Search key, Brave is also asked about the emails Google does not settle: [does it help?](#does-my-own-brave-key-help) |
| Findymail API key (`findymailApiKey`) | No | Needed only for Backfill mode |

Example input:

```json
{
  "emails": ["anshumanatrey@gmail.com", "satya.nadella@microsoft.com"],
  "aiMode": "balanced"
}
```

## What does the output look like?

Five of the six rows of a run on 2026-12-24 (build 0.2.29, no API keys, default settings, 26 seconds); the sixth was the maintainer's own address. `test.person@stripe.com` is invented on purpose.

| Email | LinkedIn URL | Confidence | Name | Headline | Company | Place | Followers |
|---|---|---|---|---|---|---|---|
| satya.nadella@microsoft.com | linkedin.com/in/satyanadella | 92% | Satya Nadella | Chairman and CEO at Microsoft | Microsoft | Redmond, Washington, United States | 12,434,993 |
| jensen.huang@nvidia.com | linkedin.com/in/jenhsunhuang | 95% | Jensen Huang | NVIDIA | NVIDIA | Los Altos, California, United States | 2,720,378 |
| lisa.su@amd.com | linkedin.com/in/lisasu-amd | 95% | Lisa Su | Chair & CEO at AMD | AMD | Austin, Texas, United States | 249,600 |
| test.person@stripe.com | | 0% | | | | | |
| info@stripe.com | | 0% | | | | | |

Rows at or above the 80% gate are **confident**: only those carry the match fee, and `passes_gate` is `true` on them. A possible match, where the name fits but nothing else ties the profile to the email, comes back at 45%, free, for you to verify before use.

One row as JSON, shortened (`signals`, the clues found on the way, and the person's own "about" text are left out here):

```json
{
  "email": "satya.nadella@microsoft.com",
  "found": true,
  "linkedin_url": "https://www.linkedin.com/in/satyanadella",
  "confidence": 0.92,
  "passes_gate": true,
  "gate_threshold": 0.8,
  "derived_name": "Satya Nadella",
  "name_source": "linkedin",
  "headline": "Chairman and CEO at Microsoft",
  "company": "Microsoft",
  "source": "google",
  "evidence": "Google result \"Satya Nadella - Chairman and CEO at Microsoft\": the profile's own address is the same as the part before the @",
  "profile": {
    "read_from": "LinkedIn page",
    "name": "Satya Nadella",
    "job_title": "Chairman and CEO",
    "company": "Microsoft",
    "company_url": "https://www.linkedin.com/company/microsoft",
    "location": "Redmond, Washington, United States",
    "country": "US",
    "school": "The University of Chicago Booth School of Business",
    "followers": 12434993,
    "websites": ["https://snscratchpad.com/"],
    "experience": [
      {"name": "Chairman and CEO", "detail": "Microsoft", "dates": "Feb 2014 - Present 12 years 11 months"},
      {"name": "Member Board Of Trustees", "detail": "University of Chicago", "dates": "2018 - Present 8 years"}
    ],
    "education": [
      {"name": "The University of Chicago Booth School of Business", "dates": "1994 - 1996"}
    ]
  }
}
```

LinkedIn asks for a login on Lisa Su's page, so her `profile` holds what Google shows and says so:

```json
{
  "read_from": "search result",
  "name": "Lisa Su",
  "job_title": "Chair & CEO",
  "location": "Austin, Texas, United States",
  "company": "AMD",
  "followers": 249600,
  "search_text": "As chair and chief executive officer at AMD, I am leading AMD's transformation into the industry's high-performance and adaptive computing leader, ...",
  "note": "LinkedIn shows this page only after a login"
}
```

## How fast is it?

24 emails are looked up at a time. 1,198 emails took 13 minutes at the 2 GB default with Read the profile off, about 5,400 an hour. Reading takes about 5 seconds per confident match, so with it on expect about 4,700 an hour. A single email takes 5 to 25 seconds.

A run has a time limit of 1 hour unless you change it. A list too long for it stops cleanly just before, with every row so far, and the run says where it stopped; raise the timeout in the run options for more.

## Common questions

### How accurate are the matches?

Measured on 2026-12-24 on people who publish both their email and their LinkedIn, so that every answer could be checked. **Right** means the exact profile they name themselves; most of the others are a second profile with the same name.

| Addresses | Got a confident match | Right |
|---|---|---|
| Work email, `first.last@company.com`, from the address alone | 55% | 93% |
| Other work emails, from the address alone | 27% | 88% |
| Personal emails (gmail.com and others), from the address alone | 17% | 90% |
| All steps together, 1,198 people who are on GitHub | 51% | 96% |

Expect your list to land between the first three rows and the last one: the more of your people are on GitHub or Gravatar, the higher.

- **Work emails** give the name and the company. A match is confident when a profile's name fits the address and the profile names that company.
- **Personal emails** give only the name. A match is confident when the profile's own address is the same as the part before the @, or the same as the person's handle on GitHub or Gravatar.
- **Several people who fit equally well** never get a confident match. One comes back as a possible match, free, when the company points to them; otherwise the row gives no link and says how many people fit.
- **GitHub, Gravatar and PGP keys** often give the full name behind a short address like `jdoe@`, and sometimes the LinkedIn link itself.

### What details come with a match?

Everything that is public without a login, in `profile`. Measured on 2026-12-24 on 360 people whose profile is known: LinkedIn opened 154 of the pages (43%) and asked for a login on the others. What Google shows was counted on 75 of them.

| Detail | Where it comes from | How often |
|---|---|---|
| Headline | Google | 98% of people |
| Followers | Google or the page | 82%, on open pages always |
| Place, company, usually the job title | Google | about 1 in 3 |
| Place, current company, about, photo | Open page | 81 to 100% of open pages |
| School | Open page | 77% |
| Languages, certifications, projects | Open page | 50 to 68% |
| Websites such as a blog, GitHub or portfolio | Open page | 42% |
| All jobs and schools with dates | Open page | 6%: LinkedIn hides them for most people |

`read_from` says whether the LinkedIn page was read or only the search result, and `note` says why a page was not. What the search shows about the person is in `search_text`, word for word.

### Does my own Brave key help?

A little. Google is searched for every email first; with your key, Brave is asked about the ones Google leaves open, one search each, and its results have to pass the same checks. Measured on 2026-12-25 on 34 people whose profile is known, from the address alone: 15 confident matches instead of 13.

If Brave refuses the key or its quota runs out, the run goes on with Google and its status message says what Brave answered.

### Does it log into LinkedIn?

No. It never logs in, uses no cookies and touches no session. The page of a confident match is opened as any visitor without an account would open it; where LinkedIn asks for a login, the page is left alone and you get what Google shows.

### How do I run it from Python or an AI agent?

Through the Apify API, with your Apify token:

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("anshumanatrey/linkedin-harvester").call(run_input={"emails": ["satya.nadella@microsoft.com"]})
for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row["email"], row["linkedin_url"], row["confidence"])
```

AI agents can call it through the Apify MCP server at https://mcp.apify.com, and n8n and Make have Apify nodes.

### Am I charged for emails that find nothing?

The $0.005 email fee covers the lookup, found or not. The $0.02 match fee applies only to a URL at or above your confidence gate, so misses and possible matches cost nothing more. An email whose Google search fails is not charged at all: its row says why in `error`.

### Is it legal to use?

It reads public information only. Use it for legitimate sales, recruiting, research and verification, follow the privacy laws that apply to you (GDPR, CCPA and local equivalents), and honor opt-out and do-not-contact requests.

## Limitations

- LinkedIn opens about 4 in 10 profiles without a login. The others come with what Google shows: the headline, mostly the followers, and for some the place, the company and the job title.
- Even an open page hides the job titles and earlier employers of most people. Hidden values are left out, never guessed.
- Up to 1 in 10 confident matches is not the exact profile, often a second profile of the same person or someone with the same name. Read the evidence before you act on a single row.
- Personal emails resolve less often than work emails, unless the person is on GitHub or Gravatar.
- Someone who is not on LinkedIn, or whose profile Google does not show, is usually not found.
- Role mailboxes (info@, support@, sales@) are skipped by design.

## Who maintains it?

Built and maintained by **Anshuman Atrey** ([@AnshumanAtrey](https://github.com/AnshumanAtrey)), who publishes a portfolio of OSINT actors on Apify Store. For a feature request or a bug, message [LinkedIn](https://linkedin.com/in/anshumanatrey) (fastest), open an issue on the GitHub repo, or write through [atrey.dev](https://atrey.dev).

## Sibling actors

| Actor | Use case |
|---|---|
| [holehe-email-osint](https://apify.com/anshumanatrey/holehe-email-osint?fpr=free-access) | Email -> registered accounts across 120+ platforms |
| [domain-history-contact-osint](https://apify.com/anshumanatrey/domain-history-contact-osint?fpr=free-access) | Domain -> previous owner, WHOIS history, archived contacts with source URLs |
| [theharvester-osint](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access) | Domain -> emails, subdomains and IPs from 54+ public sources |

## Documentation

- Apify Store: https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access
- GitHub: https://github.com/AnshumanAtrey/linkedin-harvester (docs, API and MCP examples, issues)

## Last updated

2026-12-24 (version 0.2)
