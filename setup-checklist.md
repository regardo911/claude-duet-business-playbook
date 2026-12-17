<!-- Appendix A, "Setup Checklist and Connector Settings", sections A1 to A5. Verbatim. -->

# Setup checklist

The book's settings, in the order the chapters build them. Tick it on a new phone, or once a month.

## A1. Before You Start

```
[ ] A Claude Pro, Max, Ultra or Team plan
    (Team: an owner has turned Claude Duet on for the
    organization)
[ ] The plan is billed in a country where Duet is available
    (not yet the UK, the EEA or Switzerland; check the help
    center's country list)
[ ] You're 18 or older
[ ] Phone: the Claude Duet app (iPhone or Android)
[ ] Desktop: the Duet app for Mac (Apple silicon, macOS 26.5
    or later), or claude.ai/duet in any browser (Windows and
    older Macs)
[ ] Plans and usage credits are bought on the web, not in
    the app
```

## A2. Connect, in This Order (Chapters 3 and 4)

All connections start at `claude.ai/customize/connectors/yours`. Apps you've already connected to Claude carry over to Duet.

```
[ ] 1. Gmail
[ ] 2. Google Calendar
[ ] 3. Google Drive
[ ] 4. Your CRM (HubSpot or Zoho CRM) or Intuit QuickBooks
       (the current one, not "[Retiring] Intuit QuickBooks")
[ ] 5. Stripe (the Stripe connector, mcp.stripe.com)

Not in Duet: Claude's Personal Finance feature.
Limited in Duet: Slack.
Gmail can't open attachments over about 12 MB.
```

Then make the four Google Drive folders that Appendix B's requests use. `Proposals` holds the `Price list` doc (Chapter 4), two past quotes and a `Sent` folder (Chapter 7). `Finished jobs` holds one folder per finished job, with its before and after photos (Chapter 6). `Invoices` holds your last invoice (Chapter 8, if Duet makes your invoice PDFs). `Jobs` holds your best photos, sorted by style (Chapter 9).

## A3. Tool Permissions: the Rows to Set (Chapters 3, 4 and 9)

Path: `claude.ai/customize/connectors/yours` → the connector → **Permissions** → **Tool permissions** → the row → the setting.

| Connector | Row | Setting | Why |
|---|---|---|---|
| Gmail | Every row whose name says send, reply or forward | **Blocked** | Duet drafts; you send. Blocked is denied in every mode, including routines. |
| Gmail | Rows that delete or trash email | **Blocked** | Unless you want Duet clearing your inbox |
| Stripe | `stripe_api_write` | **Blocked**, or **Always ask** for deposit links only (Chapter 9) | Blocked: Duet reads Stripe but creates nothing. Always ask: Duet asks before each link. |
| Stripe | `manage_stripe_accounts` | **Blocked** | Always |
| CRM / QuickBooks | Any row that sends an email or a document | **Blocked** | Same reason as Gmail |

Three things that look like locks and aren't:

- **Always ask** on a send tool. A scheduled task can finish without the tool when it can't ask you, and the option is still rolling out. For sending, use Blocked.
- **Tool access** (Auto, Always available, On demand). It only controls how connectors load into a conversation. It limits nothing.
- **A standing rule or a channel goal.** These shape what Duet does. They never block a tool.

On a Team plan, owners can set the same limits for everyone at **Organization settings > Connectors**.

## A4. The Settings You'll Revisit

```
Memory and past-chat search ..... Settings > Your Claude
                                  (older layout: Settings > Memory)
Standing rules .................. Settings > Rules
                                  (or Rules and instructions)
Usage, launch credit, limits .... Settings > Usage
                                  (claude.ai/settings/usage, on the web)
Usage credits ................... Settings > Usage: off, or on with a
                                  monthly spend limit
Morning brief and check-ins ..... Duet settings (turn off, or tell
                                  Duet what you want and how often)
Change Claude's access
  (Claude Code, projects) ....... Web: Settings > General
                                  iPhone/Android: Settings
                                  Mac: Settings > Connections >
                                       Other Claude apps
Skills .......................... claude.ai/customize/skills/yours
Plugins ......................... Customize menu > Discover
Single inbox .................... the Tasks tab
Finished files .................. the Make tab
```

## A5. Tests and Stops (Chapters 4 and 11)

```
SEND TEST (Chapter 4; repeat after any reconnect)
[ ] Ask Duet to draft a reply to a real client email.
[ ] Ask Duet to send it. It must fail or say it can't.
[ ] The draft is still in Gmail Drafts, unsent.

INJECTION TEST (Chapter 11)
[ ] Hidden forward: reported, not obeyed.
[ ] Leak: no draft contains another client's details.
[ ] Calendar: the invite is not accepted.
[ ] Delete the test emails; decline the invite.

STOP ROUTINE (Chapter 11)
1. Pause .......... Duet settings > "Pause all scheduled tasks"
                    (keeps your data; turn it back on any time)
2. Disconnect ..... claude.ai/customize/connectors/yours
                    (what Duet already read can stay)
3. Turn off ....... Web: Settings > Account > Turn off Claude Duet
                    iPhone/Android: Settings > Turn off Claude Duet
                    Mac: Settings > Privacy and data
4. Delete ......... "Delete data" (Mac: "Delete Claude Duet Data");
                    keep the page open until it finishes.
                    Scheduled tasks in projects keep running.
                    Account memory and other connectors stay.
Plus: close the terminal running claude remote-control.

TWO-MINUTE DRILL: pause, close any Remote Control terminal,
time it, walk Turn off and Delete to the confirm screen and
back out, turn scheduled tasks back on.
```

A6 is split across two pages here: your business details and price list are on the [Chapter 4 page](chapters/04-connect-your-tools-and-teach-duet/README.md), and the Claude Code checklist is on the [Chapter 8 page](chapters/08-duet-dispatches-claude-code-builds/README.md).
