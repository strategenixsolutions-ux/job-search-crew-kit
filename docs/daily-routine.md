# Daily routine

## Morning (5 minutes)
1. Open the Claude app (it must stay open for the loops to run).
2. In **conductor**, type: `what's waiting on me?`
3. Handle the list, top first:
   - **Code or CAPTCHA:** go to the named Chrome tab, type the code or tick the box, then tell
     the conductor `done`.
   - **A question:** answer in plain words. The conductor passes your exact words to the
     agent and saves reusable answers so you're not asked again.
   - **A draft:** open Gmail drafts, read it, edit if you like, send. No need to report it.

## During the day
- The conductor messages you when something needs you. Glance at it between meetings.
- Ask the conductor anything: "what did we apply to today?", "any replies from X?",
  "skip anything from company Y", "raise my contract floor to $80".

## Once a week (Monday)
- The conductor adds last week's numbers to `Conductor\scorecard.md` and asks for your usage
  % (menu > Settings > Usage). Give it the number.
- Ask `how are we doing?` for the short version, or `show me my dashboard` for charts.

## Things you can say to the conductor
| You say | What happens |
|---|---|
| `what's waiting on me?` | Your to-do list, newest first |
| `what did we apply to today?` | Today's applications from the ledger |
| `apply to <link>` | The right job agent claims and applies |
| `hands off <company or person>` | Nobody contacts them again |
| `change my floor to <rate>` | crew-config.md updated; agents pick it up next run |
| `restart everyone's loops` | Every agent checks its schedule |
| `move to light` / `move to full` | Job agents apply twice a day / hourly |
| `how are we doing?` | This week vs last week vs before the crew, and one suggestion |
| `show me my dashboard` | A chart page you can open in your browser |

## Once a month
- Loops expire after 30 days. The conductor renews them around day 25; if an agent goes quiet,
  open its session and say `restart your loop`.
- Ask the conductor to archive ledger rows older than 30 days if the files get long.
