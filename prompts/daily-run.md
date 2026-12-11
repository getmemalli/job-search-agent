# Daily run prompt

Use this as the prompt of a scheduled task (e.g. Mon–Sat, 08:00), or paste it into a Claude session that has the Google Drive and Google Sheets connectors and the Claude in Chrome extension enabled. You normally don't edit this by hand: `prompts/setup.md` writes a copy with every `<PLACEHOLDER>` filled in (`daily-run prompt.md` in your Drive folder).

---

Daily job search run (<SITES, e.g. Naukri + LinkedIn>). Everything lives in Google Drive; do not use files on my computer.

1. Read from the Google Drive folder "Job Agent" (folder id `<DRIVE_FOLDER_ID>`) with the Google Drive read tool: CLAUDE.md (`<FILE_ID_CLAUDE_MD>`), preference.md (`<FILE_ID_PREFERENCE>`), master_resume.md (`<FILE_ID_MASTER_RESUME>`) and application_profile.md (`<FILE_ID_APPLICATION_PROFILE>`). If an id fails, search the folder by name. Also read the Settings and Applications tabs of the tracker sheet (`<TRACKER_SHEET_ID>`).
2. Follow the "Daily run workflow" in CLAUDE.md exactly: check the application history on each site (read-only) and update the status columns; search each active site in Chrome (profile "<CHROME_PROFILE_NAME>"); skip anything applied within the re-apply gap on any site; rank by relevance with the title priority in preference.md; pick the top 5 to 10 across all sites.
3. Write all of today's application packs as ONE Google Doc titled "Applications YYYY-MM-DD" (summary table with a Site column first, then one section per job) in the Drive subfolder "applications" (folder id `<APPLICATIONS_FOLDER_ID>`), using the Drive create-file tool with content type text/markdown so it converts to a Google Doc. Do not create tailored resumes: each pack just names which base resume to upload (`<RESUME_A>` or `<RESUME_B>`).
4. Add rows with Status "Prepared" to the tracker (Site = the job site; dates as sheet serial numbers), with a link to the pack Doc in Notes.
5. Post the ranked summary to me with the Doc link.

Never click Apply, Easy Apply or submit anything, and never message anyone. If a site needs a login or shows a captcha or security check, stop that site and tell me.
