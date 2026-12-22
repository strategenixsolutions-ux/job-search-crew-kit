# Crew settings

Every agent reads this file at the start of each run. It is the ONE place to change how the
crew behaves. The setup session (see ONBOARDING.md, step 3) fills it in with you. Edit it
any time; the agents pick up changes on their next run.

Leave a line as `TBD` if you don't know yet. Agents ask you before acting on a `TBD`.

## You

- Name (as it appears on your resume): TBD
- Home metro area: TBD
- Time zone (e.g. ET, CT, PT): TBD
- Work authorization (e.g. "U.S. citizen, no sponsorship needed"): TBD
- Will relocate: no
- Travel you accept (e.g. "up to 25%"): TBD

## Quiet hours

- No agent runs between: 11 PM and 5 AM (your time zone)
- Job agents search on: Monday to Friday (add Saturday/Sunday if you want)
- Mail checks on weekends: 3 times a day (8 AM, 1 PM, 6 PM)

## Mail and messages (mail-agent)

| Account | Connector | What to check |
|---|---|---|
| TBD (a job-search Gmail is best) | Gmail | Inbox and Sent |
| (optional) TBD | Microsoft 365 | Inbox and Junk |
| (optional) LinkedIn messages | Claude in Chrome | Focused, Other, Message requests |

- Replies are drafted in the mailbox that received the email, as a reply on the original
  message, so they go out from the address the recruiter wrote to.
- New messages the crew starts (not replies) come from: TBD
- Phone number recruiters may use: TBD (or "don't offer a phone number")

## Go-live stage

- Go-live stage: test
  - `test`: each job agent applies to at most 5 jobs and stops before the final Submit on
    each, so you can check the form and say yes.
  - `light`: job agents search and apply twice a day (10 AM and 2 PM).
  - `full`: hourly, on the job-search days below.
  Tell the conductor `move to light` or `move to full` when you're ready.

## Lanes (which job agents you run)

Turn off a lane you don't want by writing `off`. You need at least one.

- Contract lane (jobs-contract): on
- Full-time lane (jobs-fulltime): on

## Contract lane

- Target titles: TBD (e.g. Project Manager, Program Manager, Delivery Manager)
- Work type accepted: TBD (C2C, W2, 1099)
- Location: TBD (e.g. remote US, or hybrid within 30 miles of home)
- Rate floor (never apply below): TBD per hour
- Rate range to quote when they ask and posted none: TBD (e.g. $70 to $90/hr). The floor
  is never in the first quote.
- One number for forms that take a single rate: TBD (usually the low end of the range)
- No rate posted: ask me first, or apply and quote the rate above: ask me first
- Skip jobs that need: TBD (e.g. clearance, SAP admin, hands-on coding, onsite)

## Full-time lane

- Target titles and levels: TBD (e.g. Director or Senior Director of Program Management)
- Location: TBD
- Pay floor (base salary): TBD
- No pay band posted: TBD (skip, or allow for VP and above)
- Apply only on the employer's own site or a real applicant system (Workday, Greenhouse,
  Lever, Ashby, iCIMS, SmartRecruiters...): yes
- Skip jobs that need: TBD

## Job sites

| Site | How the agents reach it | Lane | On? |
|---|---|---|---|
| Indeed | Indeed connector | both | TBD |
| Dice | Dice connector | contract | TBD |
| ZipRecruiter | ZipRecruiter connector | both | TBD |
| LinkedIn jobs | Claude in Chrome (search pages) | both | TBD |
| HiringCafe | Claude in Chrome | both | TBD |
| FlexJobs (paid) | Claude in Chrome | contract | TBD |
| Employer career pages | Claude in Chrome | both | yes |

## Never share (agents never type these anywhere)

SSN or any part of it, date of birth, bank details, ID numbers, passwords, verification codes.
Clients or employers you must not name (write how to describe them instead):
- TBD (e.g. "Acme Bank" -> "a regional bank")

Never on any resume or attachment (details that would identify a confidential client or
employer, such as department names, its size, state, regulators or vendors):
- TBD

## Rules you added later

Agents and the conductor append dated lines here when you give a standing instruction.
