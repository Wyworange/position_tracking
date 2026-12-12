# Summer 2027 internship tracker

A single-page tracker for summer 2027 design, UX and product internships.

- **Today**: what to apply to and which to-dos are due today, plus a 7-day look-ahead.
- **Calendar**: month grid; dots per day show planned applications, to-dos, deadlines, expected openings and past applications. Darker days are busier.
- **Recruiting timeline**: when each kind of company usually opens summer internships, through return offers and new-grad applications.
- **All roles**: role cards with fit, pay, application status, contacts and notes.

## How it runs

`index.html` is published as a Claude artifact. Its data lives in a private Notion page (Positions and Recruiting timeline databases), which the page reads and writes through the viewer's Notion connector with `claude.use("mcp")`. That way Claude, ChatGPT and Muse all edit the same rows. The page only loads data inside claude.ai; opened elsewhere it shows the layout without data. No application data is stored in this repo.

See [AGENTS.md](AGENTS.md) for the data fields and the rules any AI agent must follow when editing.
