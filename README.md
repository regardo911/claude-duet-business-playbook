# Claude Duet Business Playbook

**Turn Claude Duet into your back office. Copy the whole setup from here: Duet learns your clients and prices, then drafts your replies, quotes, follow-ups and invoice reminders while you work.**

Companion to the book *Claude Duet Business Playbook*, from [youcanbuildthings.com](https://youcanbuildthings.com).
Unofficial: not made by or affiliated with Anthropic.

Everything here is something you paste into Claude Duet, upload to your Claude account, or fill in yourself, filed by chapter. Two words first. A *channel* is a separate thread in Duet for one stream of work, like billing, and every channel reads the same memory (Chapter 6). A *skill* is a folder holding one `skill.md` file: the steps Claude follows the same way every time (Chapter 6). Pick your line below.

> Educational material, not business, legal, tax or financial advice. [Read the disclaimer](DISCLAIMER.md).

![Turn Claude Duet into your back office. Copy the whole setup from here. The example is Duet's 6:30 AM message to the book's made-up painting company: a new job, an unpaid invoice, a client question and a quiet quote, each with a draft waiting. Below it, the repo by chapter: six skills, the requests to paste, and the sheets and cards.](docs/images/hero.png)

## Start here

### "I'm starting Day 1."

1. Tick A1 in [`setup-checklist.md`](setup-checklist.md): plan, country, app. Then [Chapter 2](chapters/02-the-jobs-your-assistant-will-own/README.md): copy the blank job-map request, put in your Duet jobs and what starts each one, and paste it into Duet's main thread. Duet reads the note back.
2. [Chapter 3](chapters/03-what-every-duet-message-costs/README.md): lock Gmail send (two minutes), then price five jobs on your own meter.
3. [Chapter 4](chapters/04-connect-your-tools-and-teach-duet/README.md): connect your apps, set the rows to **Blocked**, make the Price list doc, paste your filled-in [`business-details.md`](chapters/04-connect-your-tools-and-teach-duet/business-details.md), and run the send test.

Then work down the [chapter map](#chapter-map) from Chapter 5.

### "Duet knows my business. I want tomorrow's brief to find the money."

Paste [Chapter 5](chapters/05-a-daily-brief-that-finds-the-money/README.md)'s rewrite request into Duet's main thread, then set up [Chapter 6](chapters/06-your-back-office-in-4-channels/README.md)'s four channels.

### "I want quotes out the same day, and every quote followed up."

You'll need the Price list doc ([Chapter 4](chapters/04-connect-your-tools-and-teach-duet/README.md)) and the leads channel ([Chapter 6](chapters/06-your-back-office-in-4-channels/README.md)). Then [Chapter 7](chapters/07-voice-note-to-quote/README.md) and [Chapter 9](chapters/09-follow-up-on-every-lead/README.md).

### "I finished the book and just want the files."

Use the table below.

**How to copy.** Each gray box has a copy icon at its top right. For a `skill.md`, open the file and use **Raw** or the download icon, because the rendered page shows its header as a table. For everything at once: the green **Code** button, then **Download ZIP**.

## Where each file goes

| Chapter | File or box here | Where it goes |
|---|---|---|
| 2, 4, 6, 12 | memory requests: the job map, [`business-details.md`](chapters/04-connect-your-tools-and-teach-duet/business-details.md), "Remember this for all channels" | Duet's main thread or any channel, then check **Settings > Your Claude** |
| 4 | [`price-list.md`](chapters/04-connect-your-tools-and-teach-duet/price-list.md) | a Google Doc `Price list` in the Drive folder `Proposals` |
| 3, 10 | [`cost-per-task.csv`](chapters/03-what-every-duet-message-costs/cost-per-task.csv), [`earn-versus-cost.csv`](chapters/10-earn-more-than-it-costs/earn-versus-cost.csv) | a Google Sheet (File > Import), or paper |
| 5 | brief rewrite, notification rule | Duet's main thread |
| 6, 12 | channel goals | the first message in each channel |
| 6, 7, 12 | the six skill folders | a ZIP each, uploaded at `claude.ai/customize/skills/yours` |
| 7, 9, 10 | channel requests | the channel the page names |
| 8 | job request; pull request check | the clients channel, which sends the job to your Claude Code session "Website"; the check is yours, on GitHub |
| 11 | [`failure-card.md`](chapters/11-when-duet-gets-it-wrong/failure-card.md), [`stop-routine.md`](chapters/11-when-duet-gets-it-wrong/stop-routine.md) | a note on your phone, or a printout |
| Appendix A | [`setup-checklist.md`](setup-checklist.md) | tick it on a new phone, or once a month |

## Chapter map

| Chapter | What you build | What you paste or fill | It worked when |
|---|---|---|---|
| [2](chapters/02-the-jobs-your-assistant-will-own/README.md) | your job map, as Duet's first memory note | the job map, the memory request | Duet's list of its jobs matches your map |
| [3](chapters/03-what-every-duet-message-costs/README.md) | a cost for five typical jobs | the Gmail lock, `cost-per-task.csv`, 5 test requests | all 5 rows costed in one unit |
| [4](chapters/04-connect-your-tools-and-teach-duet/README.md) | connected tools, locked send, memory note, Price list doc | Blocked rows, `price-list.md`, `business-details.md`, the send test | the send fails; the draft waits in Gmail Drafts |
| [5](chapters/05-a-daily-brief-that-finds-the-money/README.md) | a morning brief that lists new work, unpaid invoices and quiet quotes first | rewrite request, notification rule | 5 sections, 3+ money items, a draft behind each |
| [6](chapters/06-your-back-office-in-4-channels/README.md) | 4 channels with goals, skills, routines | 4 goals, 4 skill folders | a morning decision shows up in an afternoon draft from another channel |
| [7](chapters/07-voice-note-to-quote/README.md) | quotes from a voice note | voice-note script, quote request, 1 skill | a quote ready within 15 minutes, 2 edits at most, your total |
| [8](chapters/08-duet-dispatches-claude-code-builds/README.md) | client email to pull request, or invoice PDFs (Route A) | job request, pull request check | you approved a pull request without opening the code |
| [9](chapters/09-follow-up-on-every-lead/README.md) | a next touch for every open quote | sequence, "maybe" rules, new-leads request | every real quote from the last 7 days has its next touch |
| [10](chapters/10-earn-more-than-it-costs/README.md) | a weekly earn-versus-cost sheet | `earn-versus-cost.csv`, Friday tally | money moved beats cost, or you've cut until it does |
| [11](chapters/11-when-duet-gets-it-wrong/README.md) | your setup checked against 3 attacks, and a fast stop | 3 test emails, `failure-card.md`, `stop-routine.md` | all 3 tests reported, not obeyed; stopped in under 2 minutes |
| [12](chapters/12-grow-your-assistant/README.md) | your next 5 jobs, job 1 running | the queue, repeat-clients goal, 1 skill | job 1 runs as its own channel, its cost on your sheet |

Chapter 1 is reading only. The folders start at Chapter 2.

## If you used the appendices

| In the book | Here |
|---|---|
| A1 to A5 | [`setup-checklist.md`](setup-checklist.md) |
| A6 | Chapter 4 page (business details, price list), Chapter 8 page (Claude Code checklist) |
| B1 | Chapters 2, 4, 6 |
| B2 | Chapters 3, 6, 10 |
| B3 | Chapter 5 |
| B4 | Chapters 6, 12 |
| B5 | the six skill folders (the two skill changes are on the Chapter 10 page) |
| B6 | Chapters 7, 8, 9 |
| B7 | Chapter 11 (plugin phrases: Chapters 4 and 12) |

## How it fits together

![Four channels (clients, leads, billing, content), each with a skill, a routine time and the place its drafts land. All four read one memory, and every price comes from one Price list. Gmail send stays Blocked in every channel.](docs/images/four-channels.png)

The **Blocked** rows from Chapter 4 cover every channel, so the worst a routine can do with a message is leave a draft.

## What it needs

- A Claude Pro, Max, Ultra or Team plan with Duet, billed in a country where Duet is available (check the help center's country list)
- The Duet app
- Gmail, Google Calendar and Google Drive
- Stripe, QuickBooks or a CRM, if you use them
- A Google Sheet, or paper

Chapter 8's website route also needs Claude Code signed in with your subscription, git and GitHub.

## License

MIT, © youcanbuildthings.com. See [LICENSE](LICENSE).

Educational material only: check every name, amount and total before you send. Spotted a difference from the book? Open an issue.
