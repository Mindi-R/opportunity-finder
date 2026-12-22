# Opportunity Finder

Find fellowships, internships, research assistantships, master's and PhD programmes around the world, then see how good your chances are based on your CV and which skills you should learn next.

It is a single HTML page with no build step and no server. It runs fully inside Claude (claude.ai artifacts), and it also opens as a plain web page with reduced features.

**Live app:** https://claude.ai/artifact/PZdsFAhFSfj9wnF9Msfumn (you need to be signed in to claude.ai)

## What it does

- **Explore**: type the topics you care about (for example "edge AI", "public health", "climate policy"), pick a type and a region, and Claude searches the web for matching opportunities. Every search becomes a filter, so you can flip between them. A starter list of about 80 opportunities is included.
- **Chances**: with no CV, each card shows *typical odds* for how selective that opportunity is. After you upload a CV, the cards switch to *your* chance.
- **Multi-agent check**: "Check my chances" runs three Claude agents on each opportunity at the same time:
  - **Eligibility**: can you apply at all (degree, year, citizenship, deadlines)?
  - **Relevance / research fit**: how well your CV matches the topic.
  - **Admissions**: how likely you are to get in, given how selective it is.

  Their results are combined into one percentage. Opening an opportunity gives a deeper check with strengths, gaps and a tip, plus an SOP angle and labs to contact for degrees.
- **Master's & PhD**: a separate tab for degrees. It has funding and degree-level filters, its own search, and an application-kit checklist (SOP, references, tests).
- **Saved**: a simple board to track where you are with each application.
- **Skills to learn**: the skills your saved and shown opportunities ask for, compared with what your CV shows. You can ask "How do I learn this?" or for a 12-week plan.
- **My CV**: upload a PDF or Word (.docx) CV, or paste the text. You can edit your skills, add your own deadlines, choose a light or dark theme, and delete your data.
- **Deadline reminders in Google Calendar**: the deadlines you track (starred or *Preparing*) and your own dates can go into your Google Calendar, so your phone and Gmail remind you before each one. Pick when: 2 weeks, 1 week, 3 days or 1 day before. There are three ways, and the page shows whichever ones work where you are:
  - **Link Google Calendar** (on claude.ai): uses *your own* Google Calendar connector in Claude. One click adds every tracked deadline as an all-day event with popup reminders and an email reminder to your Gmail. It remembers what it added, so nothing is added twice, and it can add new ones as you star them. Claude's built-in Google Calendar connector is read-only for some accounts; the page then says so and falls back to the links below.
  - **Add to Google Calendar** links on each deadline (and in each opportunity's details): open Google Calendar in your browser, signed in with your own Gmail, with the event filled in. They work everywhere, including GitHub Pages and shared links. They use your calendar's default notification.
  - **Download calendar file (.ics)**: every tracked deadline in one file with the reminders you picked, to import in Google Calendar (Settings → Import & export), Apple Calendar or Outlook.

## Privacy

- Your CV is read in your browser. It is sent only to Claude, through your own claude.ai account, to rate your skills and estimate your chances.
- Web searches send only your keywords, types and regions, never your CV.
- Google Calendar: the page only adds and removes the deadline events it made, through your own connector and only after you click *Link Google Calendar* and allow it. It reads your calendar list once, to show which Google account is linked. Deleting your data here leaves events already in your calendar alone.
- On claude.ai, your data is saved privately to your own account. Anywhere else it stays in your browser's local storage.
- If someone shares the link with you, everything runs under **your** Claude account and usage, not theirs, and you can't see each other's data.

## Running it

**On claude.ai (full features).** Open the live link above while signed in.

**As a plain web page (browse only).** Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Without Claude you can still browse and filter the starter list, see typical odds, upload a CV, save opportunities, edit your skills and put deadlines in Google Calendar with the Add links or the .ics file. Web search, the AI agents and one-click calendar sync need Claude.

It also works on GitHub Pages: Settings → Pages → deploy from the `main` branch.

## How the chance estimate works

1. **Without AI**: a base rate from how selective the opportunity is, scaled by how many of its required skills your CV covers (the first three count as core) and by your GPA.
2. **With the agents**: the admissions agent's estimate. It drops to 0 if the eligibility agent says you can't apply, and it is scaled down when relevance is low (under 40).

These are rough guides, not predictions. Most base rates are estimates, not published acceptance figures. For master's and PhDs your SOP, references and supervisor fit matter a lot, and the app can't see those.

## Tech

- Plain HTML, CSS and JavaScript in one file, with no framework.
- [pdf.js](https://mozilla.github.io/pdf.js/) and [mammoth.js](https://github.com/mwilliamson/mammoth.js) (loaded from cdnjs) read the CV.
- Claude artifact runtime (`window.claude`) for Claude requests, web search and per-user storage, and its `mcp` capability for the viewer's own Google Calendar connector (`list_calendars`, `create_event`, `delete_event`). The page reads `create_event`'s input schema at run time with `describeTool` instead of assuming one.
- Plain `calendar.google.com/calendar/render?action=TEMPLATE` links and a generated iCalendar file for everyone else.

## Project layout

```
index.html   the whole app: styles, starter data, logic
README.md
LICENSE
```

## Contributing

Issues and pull requests are welcome, especially for corrections to the starter list (deadlines change every year).

## License

MIT, see [LICENSE](LICENSE).
