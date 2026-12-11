# Job Search Agent

An AI job search assistant built on [Claude](https://claude.ai) that **finds and prepares** job applications every day, while **you apply yourself**.

Each morning it:

1. Reads your preferences and master resume from a Google Drive folder.
2. Checks the status of your past applications (read-only).
3. Searches job sites (Naukri and LinkedIn today) in your own signed-in Chrome browser.
4. Removes duplicates and anything you applied to in the last 60 days.
5. Scores each job for relevance and picks the best 5 to 10.
6. Writes one Google Doc with an application pack for each pick: which resume to upload, why you fit, gaps to prepare for, form answers, a short cover note and a recruiter message.
7. Adds the picks to a Google Sheet tracker.
8. Posts a ranked summary to you.

On request it can also fill long company-site forms (such as Workday) and stop before anything is submitted.

> **Why "you apply yourself"?** Job sites can ban accounts for automated applying, and every application deserves a human look. The agent never clicks Apply, Easy Apply or Submit, and never messages recruiters.

---

## Contents

- [How it works](#how-it-works)
- [What you need](#what-you-need)
- [Setup](#setup)
- [Running it](#running-it)
- [Daily output](#daily-output)
- [Safety rules](#safety-rules)
- [Customising](#customising)
- [Repository layout](#repository-layout)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

---

## How it works

```
                 ┌──────────────────────────────┐
  schedule ────▶ │  Claude (scheduled session)  │
  (Mon–Sat)      └──────────────┬───────────────┘
                                │ reads
            ┌───────────────────┼─────────────────────┐
            ▼                   ▼                     ▼
   Google Drive folder    Google Sheet tracker   Chrome (your profile)
   CLAUDE.md              Applications tab       Naukri / LinkedIn
   preference.md          Settings tab           (read-only browsing)
   master_resume.md
   application_profile.md
            │                   ▲                     │
            │ writes            │ writes              │ job listings + JDs
            ▼                   │                     ▼
   applications/        new rows (Prepared)     scoring + ranking
   "Applications YYYY-MM-DD" Google Doc
                                │
                                ▼
                   ranked summary posted to you
```

There is no code to deploy. The "agent" is a set of plain-text instructions (`CLAUDE.md`), your profile files, and a scheduled prompt. Claude does the work with these tools:

| Tool | Used for |
|---|---|
| Google Drive connector | Reading your profile files, writing the daily pack Doc |
| Google Sheets connector | Reading and updating the tracker |
| Claude in Chrome extension | Browsing job sites in your signed-in browser |
| Gmail connector (optional) | Reading application replies to update status |
| Scheduled task / trigger | Running the daily search automatically |

## What you need

- A Claude plan that supports **connectors** and **scheduled tasks** (for example Claude Code on the web, or the Claude desktop app).
- **Google Drive** and **Google Sheets** connectors enabled in Claude.
- The **Claude in Chrome** extension installed in a Chrome profile where you are signed in to the job sites you want searched.
- Accounts on the job sites (the agent never signs in for you).
- Optional: the **Gmail** connector, if you want application replies tracked automatically.

## Setup

About 15 minutes. Claude does the typing; you review.

### 1. Make a Drive folder

Create a Google Drive folder (e.g. `Job Agent`) and put in it:

- `CLAUDE.md` from this repository (the agent's operating instructions)
- the `templates/` folder from this repository
- your resume file(s), e.g. `Resume_Staff_Engineer.docx` and `Resume_Architect.docx`

### 2. Run the setup prompt

Open a Claude session with the Google Drive and Google Sheets connectors enabled, and paste [`prompts/setup.md`](prompts/setup.md) with your folder link. Claude will:

- read your resume and create filled-in `master_resume.md`, `preference.md`, `application_profile.md` and `schedule.md`;
- create the `applications` output folder and the **Job Search Tracker** sheet (columns, formula and settings are defined in `CLAUDE.md`, so there's nothing to build by hand);
- write a personalised `daily-run prompt.md` with all the IDs filled in;
- list the few things it couldn't get from your resume (locations, pay, notice period, exclusions…) as questions.

### 3. Answer the questions and review

Reply to Claude with your answers in one message; it updates the files. Then skim the generated files and change anything you like. `master_resume.md` is the **only** source the agent may use for claims about you, so make sure it's right.

### 4. Sign in to the job sites

In the Chrome profile used by the Claude in Chrome extension, sign in to Naukri and LinkedIn yourself. The agent never signs in; it stops and tells you if it sees a login page, captcha or security check.

### 5. Trial run, then schedule

Paste the generated `daily-run prompt.md` into a session with the connectors and Chrome extension enabled, and check the Doc and tracker rows it creates. Adjust `preference.md` until the picks look right.

Then create a scheduled task (e.g. Monday to Saturday at 8 AM your time) with that same prompt. Optionally add a second task with [`prompts/gmail-status-check.md`](prompts/gmail-status-check.md) about 30 minutes later.

## Running it

| You want to… | Do this |
|---|---|
| Get today's picks | Let the schedule run, or paste your `daily-run prompt.md` into a session. |
| Tell it what you applied to | Update **Status** in the sheet, or just reply "applied all except X". |
| Skip a pick and teach it why | Set Status to **Skipped** and write the reason in **Notes**. The agent reads your notes and learns your preferences. |
| Fill a Workday form | Sign in on the company site, then ask: "fill the application for `<link>`". See `prompts/workday-autofill.md`. |
| Track replies from email | Enable Gmail and schedule `prompts/gmail-status-check.md`. |

## Daily output

One Google Doc per day, titled `Applications YYYY-MM-DD`:

1. **Summary table**: site, rank, score, title, company, location, posted date, apply type, link.
2. **Skipped and why**: so you can see what was filtered out.
3. **Status changes since last run**.
4. **One section per pick**: link and job ID; location, experience and salary; score with a one-line reason; which resume to upload; why it fits; gaps and risks; keywords; form answers; a cover note (≤150 words); a recruiter message (≤300 characters).

See `examples/sample-application-pack.md` for a fictional example.

## Safety rules

These are hard rules in `CLAUDE.md`. Please keep them if you fork the project.

- **Never** submit an application, click Apply / Easy Apply, or message a recruiter.
- **Never** change your job-site profile, create accounts, type passwords or enter verification codes.
- **Never** invent experience. Every claim must come from `master_resume.md`.
- **Never** re-suggest a job applied to within the re-apply gap (default 60 days).
- Browse at a human pace and **stop** on any captcha, login page or warning.
- Leave attestation, consent, terms, voluntary disclosures (gender, disability, veteran status), relatives, non-compete and AI-screening opt-out questions, and the final Submit, to you.
- Gmail access is read-only: never reply, send, label, archive or delete.

## Customising

- **Roles and ranking**: edit the title priority and scoring weights in `CLAUDE.md` ("Score relevance").
- **Exclusions**: add companies, domains or tech stacks you want skipped to `preference.md`.
- **More job sites**: add a section to `docs/` with the site's search URL pattern and how to read listings, then list it under "Active job sites" in `CLAUDE.md`.
- **Different countries**: change the locations, currency and form answers in `preference.md`.
- **Tailored resumes**: deliberately turned off. Generated resumes had formatting problems and sometimes leaked agent notes. The pack names a base resume instead.

## Repository layout

```
.
├── README.md                     ← you are here
├── CLAUDE.md                     ← agent operating instructions (copy to Drive)
├── LICENSE
├── templates/
│   ├── preference.md             ← your targets, salary, form answers
│   ├── master_resume.md          ← your experience (single source of truth)
│   ├── application_profile.md    ← fields for company-site forms (keep private)
│   └── schedule.md
├── prompts/
│   ├── setup.md                  ← one-time setup: reads your resume, fills templates, creates tracker
│   ├── daily-run.md              ← the scheduled daily prompt
│   ├── gmail-status-check.md     ← optional email status prompt
│   └── workday-autofill.md       ← how to ask for form filling
├── docs/
│   ├── naukri.md                 ← site notes and page-reading snippets
│   ├── linkedin.md
│   ├── workday.md                ← form-filling techniques
│   └── lessons-learned.md
└── examples/
    └── sample-application-pack.md
```

## FAQ

**Does it apply for me?**
No. It prepares everything and you apply. This is by design.

**Will my job-site account get banned?**
The agent only reads pages, at a human pace, in your own browser session, and stops on any warning. That keeps risk low, but always follow each site's terms of use.

**Where is my data?**
In your own Google Drive and Sheet. Nothing in this repository contains personal data. Keep your filled-in templates out of any public repository (see `.gitignore`).

**Why Google Drive instead of local files?**
A scheduled cloud session can reach Drive every day without asking for approval to access your computer.

**Can I use it without LinkedIn or Naukri?**
Yes. Remove the site from "Active job sites" in `CLAUDE.md` and add notes for the sites you use.

## Contributing

Issues and pull requests are welcome, especially:

- Notes for more job sites (Indeed, Wellfound, Instahyre and others).
- Better scoring rubrics for other roles and seniorities.
- Form-filling notes for other applicant tracking systems (Greenhouse, Lever, Ashby, SmartRecruiters).

Please never commit real personal data, account IDs or résumé content.

## License

[MIT](LICENSE)
