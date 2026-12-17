# Chapter 8: Duet dispatches, Claude Code builds

A client's request for a website change becomes a pull request you approve from your phone without reading code. Duet writes the job; Claude Code builds it on your computer.

You need three things: your site in a code repository on your computer and in your own GitHub account; that computer awake with one Claude Code command left running; and Claude Code signed in with your Claude subscription (Remote Control doesn't work with API keys). Any of those a no? Skip to [Route A](#route-a-invoice-pdfs-from-duet).

These jobs run in your own signed-in Claude Code, and each one hands back a pull request link and a summary of what changed.

![You send Duet the job, Claude Code on your computer opens a pull request, you check and merge it on GitHub, then send the client update from Gmail. Below: the command to keep running and two fixes for a broken loop.](../../docs/images/website-loop.png)

## Set up once

The book's checklist (Appendix A6):

```
[ ] Your site is in a code repository on your computer
[ ] That repository is on GitHub under your account
    (git remote -v in the folder shows a github.com address)
[ ] Claude Code signed in with your Claude subscription
    (claude in the site folder, choose "Yes, I trust this
    folder", then /login; API keys are not supported;
    unset ANTHROPIC_API_KEY and any non-Anthropic
    ANTHROPIC_BASE_URL)
[ ] In the site folder: claude remote-control --name "Website"
    (alias: claude rc). Answer y to "Enable Remote Control?"
    and, if it asks, to "Trust <directory>?" for your own site.
[ ] The computer stays awake and the command keeps running
[ ] Duet allowed in Change Claude's access
[ ] Trusted devices: read the prompt first. "This can't be
    undone."
[ ] Optional: the GitHub CLI signed in (gh auth login), so
    Claude Code can open pull requests itself
```

In your site's folder, this should print a `github.com` address. If it prints nothing, make an empty repository on github.com and ask Claude Code to push the site to it.

```bash
git remote -v
```

Start Claude Code in the folder (the path is Kestrel's; use yours):

```bash
cd ~/sites/kestrel-website
claude
```

Choose **Yes, I trust this folder**, type `/login`, and sign in with the account Duet uses. If `ANTHROPIC_API_KEY` is set, or `ANTHROPIC_BASE_URL` points away from Anthropic, remove it and open a new terminal window. Type `/exit`, then start Remote Control:

```bash
claude remote-control --name "Website"
```

Answer `y` to `Enable Remote Control? (y/n)`, and to `Trust <directory>? [y/N]` if asked. Leave it running: "Keep this computer awake and this command running, or the session stops."

Later, to give each job its own working copy of your site:

```bash
claude remote-control --name "Website" --spawn worktree
```

Optional: with the GitHub command-line tool `gh` installed and signed in, Claude Code opens the pull request itself; without it, you open it on github.com with one button. To set it up once, install `gh` and run:

```bash
gh auth login
```

Then open **Change Claude's access** (web: **Settings > General**; phone: **Settings**; Mac: **Settings > Connections > Other Claude apps**) and allow your Claude Code sessions. If Duet asks to limit the chat to trusted devices, Anthropic's Mac help page says: "This can't be undone." Not sure? Use Route A until you are.

## Send the job

Copy any photos into the site's folder first. Note your weekly limit in **Settings > Usage**. Then, in the clients channel, using Kestrel's request as your pattern:

```
Send this job to my Claude Code session "Website":

A client couldn't find cabinet refinishing on our site.
Add a "Cabinet refinishing" section to the Services page.
- Two short paragraphs: what we do (sand, prime, two
  coats, new hardware if wanted) and how long it takes
  (most kitchens in 3 to 4 days).
- Use the 3 photos in images/cabinets.
- No prices on the site. End with a "Request a quote"
  link to the existing contact page.
- Match the style of the other sections on the page.
- Open a pull request. Don't merge it.
- Reply with the pull request link and a one-paragraph
  summary of what changed and which pages you touched.
```

Expect an approval card the first few times; tap "Allow once." To keep a shared log in your site's repository, add this line to every job request:

```
When you finish, add a line to OPS-LOG.md: date, client, what changed, pull request link.
```

## Check, merge, tell the client

```
PULL REQUEST CHECK

1. Does the summary match the client's request?
   (Rosa: cabinet refinishing on the Services page.)
2. Which pages did it touch? Only the ones you expected?
   (Services page only. If it changed the home page or
   the contact form, ask why before you merge.)
3. Does the result look right?
   (If your host builds a preview for each pull request,
   open it on your phone. If not, read the summary and
   the new text in the pull request's "Files changed"
   tab, which shows the words as well as the code.)
```

Three yeses: press the green merge button on GitHub. Anything off: reply in Duet, and Claude Code updates the same pull request.

```
Tell the Website session: make the second paragraph shorter and move the photos above the text.
```

Then have the clients channel draft the client update, and send it from Gmail. Kestrel's:

```
Draft a reply to Rosa: thanks for sending your friend our way, here's the new cabinet refinishing page [link], and we'd be glad to quote her friend's kitchen.
```

Read your weekly limit again and write "Claude Code job: __% of weekly limit" under your Chapter 3 sheet. Claude Code jobs use your plan's weekly limit, not the launch credit, so they stay outside the credit column.

You're done when you've approved one pull request that started as a client email, with the three-question check, without opening the code.

## When the loop breaks

- Nothing in Duet within the hour: check your repository's **Pull requests** tab on github.com, then the **Tasks** tab in Duet. Duet only hears about a finished pull request at its next check.
- Session stopped: run the same command again in the same folder and ask Duet to resend the job. To reattach to that folder's last session, if it was recent:

```bash
claude remote-control --continue
```

## An FAQ page from your inbox

In the clients channel, ask for the questions first:

```
Read my client and lead emails from the last 3 months.
Find the 6 questions people ask most before they book
(price aside). Write a short, plain answer to each in my
tone, using only what I've actually said in my replies.
Show me the questions and answers here first.
```

Fix any answer that isn't yours, then:

```
Send this to my Claude Code session "Website": add an
FAQ page with these 6 questions and answers, linked from
the footer and the Services page. No prices. Open a pull
request, don't merge, reply with the link and a summary.
```

## Route A: invoice PDFs from Duet

No code repository? Duet makes the PDF itself, in its **Make** tab. Put your last invoice in a Drive folder named `Invoices`, then send Kestrel's request in your billing channel, with your own client, job and contact:

```
Make an invoice PDF for Brightline Dental for the
reception and two offices we finished Friday. Use the
layout of my last invoice in Drive > Invoices. Price
lines only from the Price list doc; don't add up the
total, leave it for me. Attach the PDF to a draft email
to Priya in Gmail Drafts. Don't send.
```

If the PDF isn't attached to the draft, ask Duet to save it in Drive > Invoices and attach it yourself in the Gmail app. Check the client and every line, add up the total yourself, and send it. Done when one Duet-made invoice PDF has gone out under your own check.
