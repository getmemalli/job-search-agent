# Lessons learned

Things discovered while running the agent daily for several weeks.

## Picking jobs

- **Fewer, stronger picks beat filler.** Picks scoring around 60 were almost always skipped.
- **Core language and domain matter more than keyword overlap.** Roles where the main language (e.g. Go, C++, .NET) or domain (e.g. ERP, chip design) is missing were skipped even with high skill overlap. Encode these as exclusions.
- **Frontend- or DevOps-heavy "Staff" roles** look like a title match but rarely fit a backend profile. Read the requirements, not just the title.
- **Same company, unclear team = duplicate.** Large companies post many similar reqs; if the team can't be told apart from an earlier application, skip it.
- **Recently interviewed there?** Skip that company for a few months.
- **A company that never responds** to several applications may not be hiring for real. Pause it until one application moves.
- **LinkedIn postings expire fast.** Many were gone the next morning; a daily cadence matters.
- **Job boards differ.** In one market, a large board returned mostly IT-services firms while LinkedIn supplied most product-company roles.

## Tracking

- Let the user own Status and Notes; the agent reads them every run and never overwrites them.
- Skip reasons in Notes are the best training signal. Read them every run.
- Use one task per writer: when email tracking was added, a separate scheduled task owned it so two tasks never wrote Status at once.
- Sheets "append" can insert rows and break formulas; write to the first empty row instead.

## Resumes

- Generating tailored resumes was tried and turned off: formatting broke and agent notes leaked into the documents. Naming the right base resume is safer and almost as effective.

## Email replies

- Never classify by subject line. Some rejections arrive as "Thank you for applying to …".
- Some companies' rejection emails don't name the exact role; when an email could match several rows, ask the user.

## Workday

- See `workday.md`. The two big ones: type dates with the real keyboard, and press Enter with the real keyboard in multiselect boxes.
