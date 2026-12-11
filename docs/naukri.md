# Naukri notes

Read-only. The agent uses your signed-in Chrome session; if Naukri shows a login page, it stops.

## Search

URL pattern:

```
https://www.naukri.com/<keyword>-jobs-in-<city>?experience=<years>&jobAge=<days>
```

- `<keyword>`: e.g. `staff-engineer`, `principal-engineer`, `software-architect`
- `experience`: Naukri returns jobs whose range includes this one number. Run two values (e.g. 15 and 20) to cover a 12–25 year band.
- `jobAge`: `1` for a daily run, `7` for a weekly sweep.
- Remote: `<keyword>-jobs-in-remote`.

Different keywords return a largely overlapping, personalised pool, so 2–4 searches are enough.

## Reading the result list

In the current (TopTier) UI, job cards are `div.cursor-pointer.rounded-3xl` with no links. Each card's React props hold a `jobData` object with `jobId`, `title`, `companyName`, `placeholders` (experience, salary, location), `footerPlaceholderLabel` ("N Days Ago"), `consultant` (true = recruitment agency), `jdURL` and `tagsAndSkills`.

```js
const cards = [...document.querySelectorAll('div.cursor-pointer.rounded-3xl')];
cards.map(c => {
  const k = Object.keys(c).find(k => k.startsWith('__reactFiber'));
  let f = c[k];
  for (let i = 0; i < 8 && f; i++) {
    if (f.memoizedProps?.jobData) return f.memoizedProps.jobData;
    f = f.return;
  }
}).filter(j => j && !j.consultant)
  .map(j => [j.jobId, j.title, j.companyName, j.tagsAndSkills].join(' | '));
```

Filter out IT-services and staffing companies by name if your preferences exclude them.

## Reading a job description

Open `https://www.naukri.com<jdURL>` and take `document.body.innerText` between "Job Description" and "All about us".

## Application history

`https://www.naukri.com/myapply/historypage` lists your applies with statuses such as "Application sent", "Viewed by recruiter", "Shortlisted", "Not selected". Use it to update the tracker's Site Status column.

## Quick-apply questionnaires

Many Naukri jobs open a chatbot asking "How many years of experience do you have in X?" one skill at a time, and may send the application as soon as the last answer is saved. The agent only drafts answers from the "Skill years" table in `preference.md`; you fill and send it.

## Notes

- Results are often dominated by IT-services firms. Expect most good picks to come from LinkedIn.
- Before reporting a job that redirects to a company site, check the listing still exists there.
