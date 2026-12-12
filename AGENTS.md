# Rules for AI agents editing the tracker

## Collections
- `positions`: one document per role, id = company-role slug.
  - Core: category (fit category), company, title, team, location, pay, term, posting (open|closed|unclear), fit (1-5), fitWhy, flags, url, stage (To apply|Applied|Interviewing|Offer|Rejected|Skipped), contacts [{name, role, source, confidence, url}], contactTip, linkedinSearch, notes, addedAt.
  - Applications: appliedOn (YYYY-MM-DD), appStatus, todo.
  - Calendar: planDate (day to apply), todoDue (date for todo), deadline, expectedOpen (YYYY-MM or YYYY-MM-DD for roles not posted yet).
- `timeline`: one document per recruiting window: start, end (YYYY-MM), kind (opens|results|milestone), label, companies, note, confidence, url.

## Rules
1. Search by company + title before adding a role; never duplicate.
2. Only mark a role "Applied" with official proof (confirmation email, portal status or success page). Otherwise keep "To apply", set appStatus to "Not verified: ...", and add a todo.
3. Never overwrite `notes`; it belongs to the owner.
4. Contacts come from public pages, with source link and confidence.
5. When adding a role or a to-do, set planDate or todoDue so it shows on the calendar.
6. Stamp every change with updatedBy ("<agent> (<task>)") and updatedAt (ISO time).
7. Dates are YYYY-MM-DD.
