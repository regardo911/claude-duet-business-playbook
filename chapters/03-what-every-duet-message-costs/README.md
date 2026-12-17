# Chapter 3: What every Duet message costs

Price a job before you trust it. You run five typical Duet jobs on your own account and write down what each one cost, balance before and balance after, on one sheet. About an hour.

## Step 0: lock Gmail send

Two minutes. Connect Gmail to your Claude account if it isn't already, then:

```
1. On the web, open claude.ai/customize/connectors/yours
2. Select Gmail.
3. Select the Permissions tab to see Tool permissions.
4. On every row whose name says send, reply or forward,
   choose Blocked.
```

Duet can still read mail and save drafts, and every message it writes waits in your Drafts.

## The meter and the sheet

Turn off check-ins and the morning brief in Duet's settings for the test (not "Pause all scheduled tasks": it stops row 3). Open `claude.ai/settings/usage` on a computer and pick one unit for the whole sheet: "credit $" or "% of weekly limit".

Copy the sheet onto paper or a phone note, or import [`cost-per-task.csv`](cost-per-task.csv) into a Google Sheet (File > Import > Upload).

```
COST PER TASK                      unit: ______________

#  Task               Balance   Balance   Cost
                      before    after
1  Reply draft
2  Brief on demand
3  Scheduled check
4  Connector lookup
5  Browser task
6  (optional) same
   lookup, connector
```

## Run the five jobs

One at a time: write "before", send the request, wait until Duet is done, refresh the usage page, write "after". Put your own client names in rows 1, 3 and 4.

Row 1, reply draft. Check it's in Gmail Drafts before you read the balance. If it doesn't move the balance, run that request 3 times in a row, measure across all three, and divide by 3.

```
Draft a reply to Rosa Alvarez's last email. Keep it short
and friendly. Save it as a draft. Don't send it.
```

Row 2, brief on demand:

```
Send me today's brief now: what's on my calendar, which
emails need me, and anything overdue.
```

Row 3, scheduled check. Read the balance after Duet confirms the schedule and again after the check reports back; that difference is one scheduled run.

```
In 5 minutes, check my inbox for anything from Brightline
Dental in the last week and tell me what it says.
```

Row 4, connector lookup:

```
Find the last 3 emails from Parkside Rentals and list
what each one asked for, one line each.
```

Row 5, browser task, on a work site with no connector. Duet's cloud browser hands back a price and a link.

```
Go to [your supplier]'s website and find the current
price of [the product you buy most, in the size you buy].
Tell me the price and the link.
```

Optional row 6: the same kind of fact through a connector, to compare with row 5. Then turn check-ins and the morning brief back on.

Done: all 5 rows have a cost in one unit, and you can name your most expensive row from your own numbers. A reading far above the rest means something else ran in between; run that row again.

Kestrel's finished sheet. The numbers are made up to show how a sheet reads.

```
COST PER TASK                      unit: credit $

#  Task               Before    After     Cost
1  Reply draft        412.60    410.85    1.75
2  Brief on demand    410.85    407.20    3.65
3  Scheduled check    407.20    406.10    1.10
4  Connector lookup   406.10    404.90    1.20
5  Browser task       404.90    399.30    5.60
```

## Cut the background bill

Check-ins spend from your balance every time they run. This request cuts them to two a day; paste it into Duet's main thread with your own times and your own bring and skip lists, and Duet confirms the new schedule.

```
Change how often you check my apps. Check my email and
calendar twice a day, at 6:30 am and 12:30 pm, instead
of every few hours. When you check, only bring me client
emails, new job inquiries, invoices and payments. Skip
newsletters, supplier order confirmations and anything
from no-reply addresses. Confirm the new schedule back to me.
```
