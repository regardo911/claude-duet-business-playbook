# Chapter 10: Earn more than it costs

After your first full week of Chapters 5 to 9, put every workflow on one sheet: what it cost and what money it moved. Keep what pays, cut what doesn't, and pick the plan you'll keep after the launch credit. About an hour.

Copy the sheet onto paper, or import [`earn-versus-cost.csv`](earn-versus-cost.csv) into a Google Sheet (File > Import > Upload). Add any routine of yours that isn't listed.

```
EARN VERSUS COST, week of ____

Workflow | Runs | Cost/run | Week cost | Code   | Money   | Keep
         | this | (credit  | (credit   | (% of  | moved   | or
         | week | $)       | $)        | weekly)| ($)     | cut
---------|------|----------|-----------|--------|---------|-----
Brief (Ch5)
Client replies (Ch6)
Job confirmations (Ch6)
Billing check (Ch6)
Content posts (Ch6)
New-lead replies (Ch6, Ch9)
Follow-up sequence (Ch9)
Quotes (Ch7)
Claude Code jobs (Ch8)
---------|------|----------|-----------|--------|---------|-----
TOTAL

TALLY: quotes sent ___  quotes won ___  won $ ___
```

## Fill it in

- Runs this week: from each routine's schedule and the Tasks history; for quotes and client replies, the drafts you sent.
- Cost per run: with check-ins off, run each workflow once, balance before and after. Claude Code jobs take your Chapter 8 reading in the Code column; never add a percentage to a dollar.
- Week cost: runs × cost per run. Add up the column by hand.
- Money moved, read from Stripe or QuickBooks: an invoice paid within a week of a reminder you sent, at full amount; a quote won, at its quoted value. Each dollar once, on the row that touched it last before the yes.

Two of the book's run-once requests:

```
Run the billing check now, once.
```

```
Run the follow-up check now for every open quote
```

For a row that moved no money, ask: would I pay a person this much a week to do it, and did I act on it? Fix or cut what fails. To find routines that should end:

```
List every routine and watch you're running, with its end date.
```

You're done when every row has a cost and a money line, each cost column has one unit, and real quotes sent and won are counted. Then compare money moved with total cost, turning the Code % into dollars with the per-week rule at the bottom of this page. Money moved should win, or you cut until it does.

Kestrel's sheet after week 1. The costs are made up to show how a sheet reads. The money is the book's worked example.

```
EARN VERSUS COST, Kestrel, week 1          credit $ / %

Workflow            Runs  Cost/run  Week $   Code  Money $
Brief                  7     3.65    25.55     -        0
Client replies         9     1.75    15.75     -        0
Job confirmations      1     2.10     2.10     -        0
Billing check          5     1.20     6.00     -    2,640
Content posts          2     2.40     4.80     -        0
New-lead replies      10     0.65     6.50     -        0
Follow-up sequence     5     1.60     8.00     -    4,650
Quotes                 6     2.90    17.40     -    2,520
Claude Code jobs       1       -        -     2%        0

TOTAL                                86.10    2%    9,810

TALLY: quotes sent 6   quotes won 2   won $7,170
```

## Two levers

More quotes out:

```
Change the lead-reply skill: always offer the two earliest
site-visit slots from my calendar, one weekday after 3:30
pm and one Saturday morning. Ask them to reply with 1 or 2.
```

Cash in faster:

```
Add a step to invoice-chase-kestrel: the day before an
invoice is due, draft a short "due tomorrow" note with the
payment link from the invoice. Tone: friendly, no pressure.
```

Pick one lever a week and watch its row.

## The Friday tally and the month page

Paste this; check its count against your Gmail Sent folder yourself the first two Fridays, then copy the numbers onto the TALLY line.

```
Every Friday at 4 pm, in the LEADS channel:
Count the quotes I sent this week (Gmail Sent, "Quote" in
the subject, real clients only, not my own address), how
many were won, and the total value won. List each quote
with its client, amount and status (won, lost, open).
Post it in Tasks.
```

Keep each Friday's tally on one page:

```
WEEK   QUOTES SENT   WON   WON $    DUET COST (credit $)
1
2
3
4
```

Kestrel's first month:

```
WEEK   QUOTES SENT   WON   WON $    DUET COST (credit $)
1           6          2    7,170        86.10
2           7          2    5,890        91.40
3           8          3    8,340        88.75
4           8          3    9,105        84.20
```

You want quotes sent up, wins up or steady, cost flat.

## Your plan after the launch credit

US prices; check the pricing page for your country.

| Plan | Monthly | About per week | What it changes in Duet |
|---|---|---|---|
| Pro | $20 | $4.62 | Opus 5.5 only, Duet picks effort |
| Max | $100 | $23.08 | Fable 5.2 or effort choice; more room |
| Ultra | $200 | $46.15 | Fable 5.2 or effort choice; the most room |

"About per week" is the monthly price × 12 ÷ 52, a dollar ceiling for the Code column: on Max, a Claude Code job that used 2% of the weekly limit costs at most about 46 cents.

Pick the smallest plan whose weekly limit covers the rows you keep. Watch the weekly bar in **Settings > Usage** for a full week; if it runs out midweek, trim rows or move up a plan.
