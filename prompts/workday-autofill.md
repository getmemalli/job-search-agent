# Workday (company-site) autofill

Long company-site forms are tedious. The agent can fill most of them while you keep control of the sensitive parts.

## How to ask

1. Open the job's "Apply" link and **sign in or create the account yourself**.
2. Tell Claude: "Please fill the application: `<apply URL>`".

## What happens

| Step | Who |
|---|---|
| Sign in / create account, email verification | You |
| Open `<job URL>/apply/applyManually` (skips the resume-parse step) | Agent |
| My Information: name, address, phone, source, previous employment | Agent |
| My Experience: every job (title, company, location, dates, description), education, skills, websites | Agent |
| Attach the resume file | You (the agent can't use your file picker) |
| Application Questions: work authorisation, sponsorship, notice period, salary expectation | Agent, from `application_profile.md` |
| Attestation, consent / terms, SMS opt-in, AI-screening opt-out, relatives, non-compete | You |
| Voluntary Disclosures (gender, ethnicity, disability, veteran status) | You |
| Review and Submit | You |

The agent stops and posts a summary of what it filled and what's left for you.

See `docs/workday.md` for the techniques that make Workday fields accept input.
