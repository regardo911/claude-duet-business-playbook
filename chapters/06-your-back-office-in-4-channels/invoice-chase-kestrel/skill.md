---
name: invoice-chase-kestrel
description: Use when checking for unpaid or overdue
  invoices for Kestrel Painting and drafting payment
  reminders. Runs in the billing channel every weekday
  and whenever I ask who owes me money.
---

# Invoice chase

1. Read open invoices from Stripe and QuickBooks. Read
   only. Never create, change or void anything.
2. For each invoice, look up the client's payment terms
   in memory. If none are saved, use 14 days.
3. An invoice is past due when today is after its due
   date by those terms. Skip any invoice I've told you
   was paid outside Stripe or QuickBooks.
4. Skip any invoice that already has an unsent reminder
   in Gmail Drafts. One draft per invoice.
5. Pick the tone by days past due:
   - 1 to 7 days: friendly nudge, assume they forgot.
   - 8 to 21 days: polite and direct, ask for a date.
   - 22+ days: firm, mention the original due date and
     ask for payment this week. Then tell me in Tasks.
6. Copy the invoice number and amount exactly from the
   invoice. Never add, round or recalculate an amount.
7. Include the payment link from the invoice if one
   exists. Never create a new one.
8. Save each reminder to Gmail Drafts. Never send.
9. Post one line in the billing channel: how many
   reminders drafted, total amount past due.

Why step 4: we once had two reminders drafted for the
same invoice. Why step 6: totals come from the invoice,
not from arithmetic.
