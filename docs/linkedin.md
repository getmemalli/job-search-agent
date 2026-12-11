# LinkedIn notes

Read-only: search and read job pages only. Never press Easy Apply, Apply, Save or Message.

## Search

```
https://www.linkedin.com/jobs/search/?keywords=<kw>&location=<City%2C%20State%2C%20Country>&f_TPR=r86400&sortBy=DD
```

- `f_TPR=r86400`: past 24 hours (`r604800` = past week)
- `sortBy=DD`: most recent first
- Remote: `location=<Country>&f_WT=2`

LinkedIn redirects to `/jobs/search-results/`. Wait for the redirect to finish before running page scripts (a script that sleeps across the navigation fails with "target navigated").

## Reading the result list

Cards have no links. Each card has `componentkey="job-card-component-ref-<jobId>"`. Scroll the last card into view a few times to load ~25 per page, then de-duplicate:

```js
const seen = new Set();
[...document.querySelectorAll('[componentkey^=job-card-component-ref-]')]
  .filter(c => { const k = c.getAttribute('componentkey'); if (seen.has(k)) return false; seen.add(k); return true; })
  .map(c => c.getAttribute('componentkey').replace('job-card-component-ref-', '') + ' | ' +
       [...new Set(c.innerText.replace(/\(Verified job\)/g, '').split('\n').map(s => s.trim()).filter(Boolean))].slice(0, 4).join(' | '));
```

## Reading a job

Open `https://www.linkedin.com/jobs/view/<jobId>/`. The description is between "About the job" and "About the company". The top of the page shows the location, "N hours ago" (or "Reposted"), applicant count, and whether it's **Easy Apply** or **Apply** (company site).

A quick way to triage is to pull only the lines that mention years and languages:

```js
const t = document.body.innerText;
const body = t.slice(t.indexOf('About the job'), t.indexOf('About the company'));
body.split('\n').filter(s => /year|Java\b|Python|Go\b|Golang|C\+\+|\.NET|React|TypeScript|Kafka/i.test(s));
```

## Notes

- Record Site = LinkedIn, Job ID = the LinkedIn jobId, Job URL = the `/jobs/view/<id>/` URL.
- Tool output that contains URL query strings may be blocked; print paths only.
- Postings expire quickly (often within 1–3 days), so a daily run matters.
- Skip Promoted listings from staffing firms, and jobs LinkedIn already marks as Applied.
