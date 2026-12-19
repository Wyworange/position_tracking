# Rules for AI agents editing the tracker

## Where the data lives
The data is in Notion, page "Summer 2027 internship tracker" (https://app.notion.com/p/434ff2d7725481e0b9ffdac3f1b96785), in the owner's private workspace. Claude, ChatGPT and Muse edit it through their Notion connectors; the page in this repo reads and writes the same rows through the viewer's Notion connector inside Claude. The old Claude artifact db (`positions`, `timeline`) is a read-only fallback copy from 2026-12-12 and is no longer updated.

- **Positions** database (collection://434ff2d7-7254-819c-97d5-000bc986508c): one row per role. Role (title), Company, Key (unique company-role slug), Stage (To apply|Applied|Interviewing|Offer|Rejected|Skipped), Category, Fit (1-5), Fit why, Flags, Plan date, To-do, To-do due, Deadline, Applied on, App status, Expected open (YYYY-MM), Posting (open|closed|unclear), Location, Pay, Term, Team, Link, Contacts (one per line: Name | role | confidence | source | link), Contact tip, LinkedIn search, My notes (owner only), Added on, Updated by.
- **Recruiting timeline** database (collection://434ff2d7-7254-81ad-b44a-000ba1090c7a): Label, Key, Kind (opens|results|milestone), Start, End (YYYY-MM), Companies, Note, Confidence, Link, Updated by.

## Rules
1. Search by Company + Role before adding a role; never duplicate.
2. Only mark a role "Applied" with official proof (confirmation email, portal status or success page). Otherwise keep "To apply", set App status to "Not verified: ...", and add a todo.
3. Never overwrite `My notes`; it belongs to the owner.
4. Contacts come from public pages, with source link and confidence.
5. When adding a role or a to-do, set Plan date or To-do due so it shows on the calendar.
6. Stamp every change in "Updated by" ("<agent> (<task> YYYY-MM-DD)"). Notion records the edit time itself.
7. Dates are YYYY-MM-DD.
8. Do not delete rows; set Stage to Skipped.
