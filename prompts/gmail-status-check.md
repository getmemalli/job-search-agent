# Email status check prompt (optional)

Run as a **separate** scheduled task (e.g. 30 minutes after the daily run) with the Gmail and Google Sheets connectors. Keep it separate so only one task writes Status from email.

---

Check my Gmail for replies to job applications since the last check and update the tracker sheet (`<TRACKER_SHEET_ID>`, Applications tab).

Rules:

- Gmail is read-only: never reply, send, draft, forward, label, archive, mark read or delete.
- Search every job-related email since the last check without excluding any subject: applicant-tracking senders (e.g. ashbyhq.com, greenhouse-mail.io, myworkday.com, lever.co, smartrecruiters.com, icims.com, eightfold.ai), company recruiting addresses, and words like application, applying, candidacy, interview, recruiter, offer. Page through all results.
- Read the full body of every one of those emails. Never judge by subject or snippet: some companies send rejections with a subject like "Thank you for applying". Treat an email as an acknowledgement only after reading it.
- Match each status email to a tracker row by company + role title, plus applied date or requisition id when a company has several rows. If an email fits more than one row, or no row, don't update anything; list it for me.
- Status mapping (Status column): rejection or role filled/closed = Rejected; interview or assessment invite = Interview; recruiter call or screening request = Recruiter Call; offer = Offer. Never downgrade a status I set (Applied < Recruiter Call < Interview < Offer; Rejected and Withdrawn are final).
- Append a dated line to Notes, e.g. "Gmail 09-Dec-2026: rejection email". Write only the Status and Notes cells, one at a time; never add rows or write any other column.
- Report to me only when a status changed or something needs me: interview or assessment invites with deadlines first, then updated rows, then unmatched or ambiguous emails.
