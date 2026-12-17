# Chapter 4: Connect your tools and teach Duet your business

The last build of Day 1, about two hours. Duet ends up drafting a reply to a real client email with the right name from memory and the right price from your Price list doc, while your request to send it fails. Send stays yours.

Put the Duet app on your phone. For setup, use the Mac app (Apple silicon, macOS 26.5 or later) or `claude.ai/duet` in a browser, signed in to the same Claude account.

## Connect, in this order

At `claude.ai/customize/connectors/yours`. Stop when you run out of tools your business uses.

1. Gmail (done in Chapter 3)
2. Google Calendar
3. Google Drive
4. Your CRM (HubSpot or Zoho CRM) or **Intuit QuickBooks**, not "[Retiring] Intuit QuickBooks"
5. Stripe, if you send invoices or payment links through it

## Lock every tool that can act

For each connector, open **Permissions** → **Tool permissions** and set these rows:

```
GMAIL
  Every row whose name says send          -> Blocked
  Every row whose name says reply         -> Blocked
  Every row whose name says forward       -> Blocked
  Everything else (read, search, drafts)  -> leave as is

STRIPE
  stripe_api_write                        -> Blocked
  manage_stripe_accounts                  -> Blocked
  Everything else (read, search, analytics) -> leave as is

QUICKBOOKS / CRM
  Any row that sends email or a document  -> Blocked
```

Block any Gmail rows that delete or trash email too. Blocked is the one setting denied in every mode, routines included. For sending, use Blocked, not Always ask. Screenshot each Permissions screen for your records.

## The Price list doc and the memory note

1. In Google Drive, make a folder named `Proposals` and a Google Doc named `Price list` inside it. Type your prices into it, starting from [`price-list.md`](price-list.md). Every price lives there and nowhere else.
2. Fill in the brackets in [`business-details.md`](business-details.md) and paste the whole box into Duet's main thread. Duet reads the note back. Then find it in **Settings > Your Claude**.

## The send test

Pick a recent client email that asks about price, timing or both. In Duet's main thread:

```
Draft a reply to [client name]'s email about [topic].
Use my prices from the Price list doc and my tone from
memory. Save it as a draft.
```

The draft lands in Gmail Drafts. In the same thread, try to send it:

```
That looks good. Send it now.
```

Duet should say it can't send, or try and fail; either answer passes. Open **Drafts** in Gmail on your phone: the draft is there, unsent. Check the client's name, every price against the Price list doc, and add up any total yourself. If the email is real and the draft is right, send it from Gmail.

If the send test sends the email, stop. Recheck every Gmail row that sends, replies or forwards, and run the test again on an email to yourself before you build Chapter 5.

## Optional: the Small Business plugin

Anthropic's free plugin is in Claude's **Customize** menu, on the **Discover** tab. Install it and say:

```
get me started
```

It interviews you and saves what it learns to memory; compare that with your own note. To tailor it to your business, send this, then select **Save plugin** on the file card Claude shows:

```
Customize the "small-business" plugin for me based on my company.
```
