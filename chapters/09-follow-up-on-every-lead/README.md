# Chapter 9: Follow up on every lead

Every quote you send gets its next touch: an email with a photo on day 3, a call on day 7. Duet drafts each touch in the leads channel; you send, and you make the call. An hour, then five minutes a day for a week.

![Quote sent, then a day-3 email with a photo and a text, then a day-7 voicemail script and call card. When the lead replies, Duet tells you: yes is WON, no is LOST, and four maybe answers each get a draft.](../../docs/images/lead-path.png)

## The sequence

In Drive, make a folder named `Jobs` with one subfolder per style of work you quote, each holding 2 or 3 of your best "after" photos.

Paste Kestrel's sequence into your leads channel, with your own timing, folders and sources. Duet confirms one line per rule; make sure the stop rule survived.

```
This is a standing job for the LEADS channel. Save it and
follow it every time.

FOLLOW-UP SEQUENCE for every quote I send.
Find quotes in my Gmail Sent folder with "Quote" in the
subject (or in my CRM at the stage "Quote sent").

Day 3 after the quote, if no reply:
- Draft a short email in my tone: one line about their job,
  one photo of a similar finished job from Drive > Jobs >
  [the matching style folder], and one easy question
  ("Any questions I can answer?").
- Also draft the same message as a text, for me to send
  from my phone. Put the text in Tasks.

Day 7 after the quote, if no reply:
- Write a voicemail script under 30 seconds and a call card.
  Put both in Tasks for my lunch break.

Rules:
- The moment a lead replies, stop their sequence and tell
  me in Tasks.
- If they say no, draft a short thank-you and mark the quote
  closed. Tell me in Tasks.
- Names and terms from memory. Any price only from the
  quote itself or the Price list doc. Never re-add a total.
- Drafts only. I send. I call.
- Run this check every weekday at 12:30 pm, with the leads
  routine you already have.

Confirm this back to me in one line per rule.
```

Add the "maybe" rules:

```
When a lead replies with anything other than yes or no:
- "Still deciding" or "need to talk it over": thank them,
  and pause their sequence for the number of days they
  named (or 5 days if they didn't). Then resume at day 7.
- Price ("more than we expected"): draft a reply offering a
  smaller scope priced only from the Price list doc, such
  as walls only without ceilings. Never offer a discount
  I haven't approved.
- Timing ("not until next month"): draft a reply with the
  first open week after the date they gave, and set their
  next touch for one week before it.
- Another quote: draft a reply that lists what's included
  in ours (prep, two coats, cleanup) and attach one photo
  of a similar finished job.
Put each draft in Gmail Drafts and tell me in Tasks.
```

A yes or no by phone never reaches your inbox. Tell Duet in a voice note, which stops the sequence. Kestrel's:

```
The Okafors booked for the 20th
```

## What lands in your drafts

Kestrel's Willow Ct touches, written by hand. Day 3, the email in Gmail Drafts and the text in Tasks:

```
EMAIL DRAFT (Gmail Drafts)
Subject: Your exterior at 18 Willow Ct

Hi Mia,

Just checking in on the exterior quote from Friday. Here's
a house we finished on Linden Street last fall with a
similar color change, in case it helps you picture it.
Any questions I can answer?

Thanks, [owner's name]
[photo: Linden St, after]
```

```
TEXT DRAFT (Tasks)
Hi Mia, it's [name] from Kestrel. Checking in on the
exterior quote for Willow Ct. Here's a similar house we
did last fall. Happy to answer anything. [photo]
```

Day 7, in Tasks:

```
VOICEMAIL SCRIPT (under 30 seconds, say it in your words)
Hi Mia, it's [name] from Kestrel Painting. I'm calling
about the exterior quote for Willow Ct. We've got an
opening the week of the 20th, and I wanted to see if you'd
like it. A 30% deposit holds the date. Call or text me back
on this number. Thanks.
```

```
CALL CARD
Who:        Mia and James Okafor, 18 Willow Ct
Quote:      $4,650, exterior, single-story (from the quote)
Sent:       Friday. Day-3 email and text sent Monday.
They cared: the color change on the front; whether we
            pressure-wash first (yes, it's in the quote)
Ask for:    a start date. Offer the week of the 20th.
If yes:     deposit $1,395 (30% of $4,650, check it),
            link by text or email today.
```

No photo attached? Attach it from Drive in the Gmail app, and if it keeps happening, name the exact folder and shot in the request.

## New leads every morning

With your own lead sources:

```
Every weekday at 6:15 am, in the LEADS channel:
- List every new inquiry since yesterday's check: website
  form, email, and any directory or booking site I use.
- Draft a first reply to each in my voice, offering two
  site-visit times from my calendar.
- Flag any inquiry that needs a site visit before a price,
  and any that's outside what we do.
- Put the list at the top of my morning brief.
```

Then move the Chapter 6 leads routine to match, so nothing that lands between 6:15 and 6:30 slips past:

```
Change your 12:30 leads routine: find job inquiries that
came in since 6:15 am, not 6:30 am.
```

Carrying a lot of open deals? Add:

```
Also list every open deal with no touch in 7 days.
```

## Deposit links

The one lock the book opens, a little:

```
claude.ai/customize/connectors/yours > Stripe > Permissions
  stripe_api_write         -> Always ask
  manage_stripe_accounts   -> Blocked (leave it)

Gmail send, reply, forward -> Blocked (leave them)
```

With **Always ask**, Duet shows an approval card for every link, so links get made on request, never by a routine. If your screen doesn't show **Always ask** yet, leave `stripe_api_write` Blocked and make the link in Stripe yourself. Kestrel's request:

```
The Okafors said yes for the 20th. Make a deposit link for $1,395 and put it in a reply to Mia.
```

Check the amount on the card, tap "Allow once", then read and send the reply from Gmail Drafts. Sending fewer than one deposit link a week? Set the row back to Blocked.

## Check every open quote

```
List every quote I sent in the last 7 days, the client, the amount, and its next touch with the date.
```

Every real quote in your Gmail Sent folder from the last 7 days should be on the list, and your Chapter 7 sample shouldn't. Send whatever is due today, and put tomorrow's call cards on your lunch break.

To price a run, with check-ins off, read your balance before and after this, and write it under your Chapter 3 sheet as "Follow-up run":

```
Run the follow-up check now for every open quote
```

You're done when every real quote from the last 7 days has its next touch drafted or sent, and none sits with no reply and no follow-up.
