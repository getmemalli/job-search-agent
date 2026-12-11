# Application Profile (for company-site forms such as Workday)

Used to fill "Apply on company site" forms. **This file holds personal data: keep the filled-in copy only in your private Drive, never in a public repository.**

The agent leaves a field blank if the value here is missing. It never creates accounts, types passwords, enters verification codes, or presses Submit.

## Personal

| Field | Value |
|---|---|
| First name | |
| Last name | |
| Preferred name | |
| Email | |
| Phone (with country code) | |
| Country | |
| Address line 1 | |
| City | |
| State | |
| Postal code | |
| LinkedIn | |
| Portfolio (mention in text answers) | |
| Websites (Workday): 1 = LinkedIn, 2 = GitHub | |
| How did you hear about us | <e.g. the job board it came from> |
| Previously worked for this company? | No, except <former employers> |
| Legally authorised to work in <country> | |
| Need visa sponsorship | |
| Willing to relocate | |
| Notice period / earliest start | |
| Current / last CTC | |
| Expected CTC | |

## Sensitive / voluntary fields

Leave these for the user unless they explicitly fill in a value here.

| Field | Value |
|---|---|
| Gender | Prefer not to say |
| Date of birth | |
| Disability / veteran / ethnicity | Prefer not to say |

## Work history (exact, matching the resume)

| # | Title | Company | Location | From | To | Current? |
|---|---|---|---|---|---|---|
| 1 | | | | MM/YYYY | MM/YYYY | |
| 2 | | | | | | |

Role descriptions: copy 3–4 bullets per role from `master_resume.md`. Workday boxes are plain text; avoid `< > [ ] " { } \` characters.

## Education

| Degree | Field | Institution | From | To | Grade |
|---|---|---|---|---|---|
| | | | | | |

Some US-style forms map degrees differently (e.g. a master's in computer applications → "Master's Degree", field "Computer and Information Science"). Note your preferred mapping here.

## Skills (for the Workday "Skills" box)

<comma-separated list, e.g. Java, Python, Microservices, Distributed Systems, AWS, Kubernetes, PostgreSQL, Generative AI>

## Languages

<e.g. English (fluent)>

## Company-site flow (who does what)

1. Agent opens the company link in the user's Chrome profile.
2. **User** signs in or creates the account (password, email verification).
3. Agent chooses "Apply Manually" and fills My Information, My Experience (work history, education, skills, links) and Application Questions from this file and the job's pack.
4. **User** attaches the resume when prompted and answers sensitive / voluntary questions.
5. Agent stops before Voluntary Disclosures / Review and posts a summary. **User** checks it and presses Submit.
