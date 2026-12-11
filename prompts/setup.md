# First-time setup prompt

Run this once, in a Claude session with the **Google Drive** and **Google Sheets** connectors enabled. It reads your resume, fills in the profile files for you, creates the tracker and the output folder, and writes your personalised daily prompt. You only review and correct.

**Before you run it**, put these in one Google Drive folder (e.g. `Job Agent`):

- `CLAUDE.md` from this repository
- the `templates/` folder from this repository
- your resume file(s), e.g. `Resume_Staff_Engineer.docx` and `Resume_Architect.docx` (PDF or Google Doc also works)

Then paste the prompt below, replacing `<DRIVE_FOLDER_LINK>`.

---

Set up my job search agent. My Google Drive folder is `<DRIVE_FOLDER_LINK>`.

1. Read `CLAUDE.md` and the files in the `templates/` subfolder of that folder. Follow CLAUDE.md's rules throughout.
2. Read every resume file in the folder. If there is more than one, treat each as a variant (e.g. one for engineering roles, one for architect roles) and note which titles each fits.
3. Create these files in the folder (as new Google Docs, keeping the template's structure and headings), filled in from my resume:
   - **master_resume.md**: contact (city and years only), headline and summary variants per resume, core skills, every role with its dates and achievement bullets copied faithfully, education, a highlight bank (best proof point per theme), and talking points such as gaps. Do not add anything that isn't in my resume.
   - **preference.md**: target roles (primary, secondary, stretch) from my titles and seniority; experience band (my total years, roughly −8 to +4); skills to weight highest; preferred domains from my experience; standard form answers you can infer (total experience, highest qualification); and a draft "Skill years" table estimated from the dates of the roles where each skill appears. Mark each estimate with `(estimate)`.
   - **application_profile.md**: name, email, phone, city and links from my resume; the full work history table with MM/YYYY dates; education; and a skills list. Leave sensitive or voluntary fields as "Prefer not to say".
   - **schedule.md**: copy the template.
4. Anything you can't get from my resume, leave as `❓ <question>` in the file. Typically: locations and remote preference, current and expected pay, minimum acceptable pay, notice period, work authorisation and sponsorship, companies or domains to exclude, former employers to flag, and which job sites I use.
5. Create the `applications` subfolder and the **Job Search Tracker** sheet exactly as described in CLAUDE.md ("Tracker"). Record the sheet ID in `schedule.md`.
6. Write **daily-run prompt.md** in the folder: the contents of `prompts/daily-run.md` from this repository with every placeholder filled in (folder IDs, file IDs, sheet ID, resume file names). Leave `<CHROME_PROFILE_NAME>` for me if you don't know it.
7. Reply with:
   - links to the files and the tracker you created,
   - a short list of every `❓` question, so I can answer them all in one message (when I do, update the files),
   - anything in my resume that was ambiguous (e.g. overlapping dates, a missing end date).

Never invent experience, skills or numbers. Don't apply to anything or open any job site during setup.
