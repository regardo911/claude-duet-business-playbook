# Chapter 6: Your back office in 4 channels

Four Duet channels (clients, leads, billing, content), each with a written goal, a skill and routines on a schedule, all reading one shared memory. About two hours, plus a few minutes in the afternoon.

![Four channels (clients, leads, billing, content), each with a skill, a routine time and the place its drafts land. All four read one memory, and every price comes from one Price list. Gmail send stays Blocked in every channel.](../../docs/images/four-channels.png)

## Channels and goals

Create four channels in Duet named exactly `clients`, `leads`, `billing` and `content`. In Google Drive, make a folder named `Finished jobs` with one subfolder per finished job holding its before and after photos; the content channel reads it.

A goal message has five parts:

1. The channel's name
2. A one-line goal, in money terms where you can
3. The tools it uses
4. The skill it runs
5. Its routines, with times

Kestrel's four, as worked examples. Copy the shape, change the tools, routines and times to fit your business, and paste each as the first message in its channel. Duet confirms the job back.

```
This is your standing job for the CLIENTS channel. Save it
as this channel's instructions and follow it every time.

Goal: every client email gets a reply drafted the same day,
in my tone, so no paying client waits on me.
Tools: Gmail, Google Calendar, Drive (job photos), memory.
Skill: client-reply.
Routines: every Thursday at 4 pm, draft a confirmation to
each client booked for next week, with the date, start time
and what we're doing.
Drafts go to Gmail Drafts. I send.
```

```
This is your standing job for the LEADS channel. Save it as
this channel's instructions and follow it every time.

Goal: every new job inquiry gets a reply drafted within one
check-in, offering a site visit or a quote.
Tools: Gmail, Google Calendar (my free slots), Drive (Price
list, past job photos), memory.
Skill: lead-reply.
Routines: every weekday at 12:30 pm, find job inquiries
that came in since 6:30 am and draft a reply to each.
Drafts go to Gmail Drafts. I send.
```

```
This is your standing job for the BILLING channel. Save it
as this channel's instructions and follow it every time.

Goal: no invoice goes past due without a reminder drafted
the same day.
Tools: Stripe and QuickBooks (read only), Gmail, memory.
Skill: invoice-chase-kestrel.
Routines: every weekday at 4 pm, find invoices past due by
each client's terms in memory and draft one reminder per
invoice.
Drafts go to Gmail Drafts. I send. Never change anything
in Stripe or QuickBooks.
```

```
This is your standing job for the CONTENT channel. Save it
as this channel's instructions and follow it every time.

Goal: two before-and-after posts a week that show a
finished job and make the next customer call us.
Tools: Drive (folder "Finished jobs"), Google Calendar
(which jobs finished), memory.
Skill: job-post.
Routines: every Tuesday and Friday at 3 pm, draft one post
from the most recent finished job with before and after
photos. Put the draft in Tasks for me to approve and post.
Never name a client without asking me first.
```

If a confirmation shortens your goal:

```
Keep the goal word for word.
```

Keep client names, terms and prices out of the goals. They live once, in memory and the Price list doc.

## The four skills

| Folder | Channel |
|---|---|
| [`invoice-chase-kestrel/`](invoice-chase-kestrel/skill.md) | billing |
| [`client-reply/`](client-reply/skill.md) | clients |
| [`lead-reply/`](lead-reply/skill.md) | leads |
| [`job-post/`](job-post/skill.md) | content |

The book gives `client-reply`'s description; the other two are ours, in the same shape.

1. GitHub shows a `skill.md`'s header as a table, so copying the rendered page loses the `---` lines. Click **Raw** (or the download icon) and save it as `skill.md`, or take the folders from **Code → Download ZIP**.
2. Change Kestrel's details in the `description` and the steps. Keep the folder name, or rename it, change the `name` line to match and use the new name on the goal's Skill line.
3. Compress the folder into a ZIP with the folder at the top level (Mac: right-click, Compress; Windows: send to a compressed folder).
4. Upload it at `claude.ai/customize/skills/yours` and turn it on. If the upload is refused, check that code execution and file creation are on.
5. Try it. For the invoice chase, ask in the billing channel and check the answer follows your steps:

```
Who owes me money?
```

## Routines

Kestrel's four routines, together:

| Channel | When | Produces | Lands in |
|---|---|---|---|
| Clients | Thursdays, 4 pm | Confirmation for each job next week | Gmail Drafts |
| Leads | Weekdays, 12:30 pm | Reply to each new inquiry since 6:30 | Gmail Drafts |
| Billing | Weekdays, 4 pm | One reminder per past-due invoice | Gmail Drafts |
| Content | Tuesdays and Fridays, 3 pm | One before-and-after post | Tasks |

Routines run on their own; with Gmail send Blocked, the most one can do with a message is leave a draft. Every Duet row on your job map gets a channel or stays in the main thread. If a routine changes a row, update the note, as Kestrel did:

```
Update my job map note: before-and-after posts run Tuesday and Friday at 3 pm.
```

See what's running (you should see four), once a week for the first month:

```
List every routine you're running, with its schedule and channel.
```

Pause one by asking its channel:

```
Stop the Tuesday post routine until I say so
```

## A decision every channel keeps

In the morning, in the clients channel, save one real decision:

```
Remember this for all channels: [decision].
```

Kestrel's, as the book prints it:

```
Remember this for all channels: Parkside Rentals units
get eggshell finish, not flat, from now on, because it
wipes clean between tenants.
```

Find it in **Settings > Your Claude**; if it isn't there, it isn't saved. A few hours later, ask the leads channel for something that depends on it. Kestrel's draft should say eggshell:

```
Draft a reply to a Parkside inquiry about repainting unit 6A.
```

## Price the routines, check the locks

With check-ins off, send this in each channel, read your balance before and after, and add four rows to your Chapter 3 sheet. Turn check-ins back on.

```
Run your scheduled job now, once, exactly as you would
at its normal time.
```

In Gmail Drafts, match every past-due invoice to one billing reminder; with nothing past due, Duet should say so. At `claude.ai/customize/connectors/yours`, Stripe's `stripe_api_write` and every Gmail row that sends, replies or forwards should still read **Blocked**.

You're done when the morning decision shows up in an afternoon draft from another channel. Billing has a reminder for every past-due invoice, or reports none. The billing goal names its tools. The Blocked rows still read Blocked.
