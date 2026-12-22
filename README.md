# Job-Search Crew Kit

A small team of Claude agents that runs your job search from morning to night: they search
job boards, tailor your resume, apply, read recruiter email and draft replies, and keep a
record of everything. You stay in charge: you send every email, type every code, and answer
the questions only you can.

**New here? Open `Prep-Guide.pdf` first (print it and fill it in), then follow `ONBOARDING.md`.**

## The crew

| Agent | What it does |
|---|---|
| **conductor** | Your one point of contact. Hands out work, stops duplicates, keeps the ledgers, checks everyone's health every 2 hours. |
| **mail-agent** | Reads Gmail (and LinkedIn messages if you want). Drafts replies with the right resume attached. Never sends. |
| **jobs-contract** | Finds contract roles, tailors a resume per job, applies. |
| **jobs-fulltime** | Finds full-time roles, applies on the employer's own site, flags fake listings. |

## How a job moves
1. A job agent finds a posting and sends `CLAIM-JOB` to the conductor.
2. The conductor checks the ledger (same job, or same company in 60 days?) and says GO or STOP.
3. The agent tailors your resume from your career database and applies.
4. If the site needs a code, sign-in or CAPTCHA, the conductor tells you which Chrome tab.
5. The agent reports `APPLIED`; mail-agent matches the confirmation email.
6. When the company answers (rejection, screen, interview, offer), mail-agent reports an
   `OUTCOME` and the weekly scorecard shows what's working.

Email works the same way: `CLAIM-EMAIL`, GO, draft, you send, mail-agent sees it in Sent.

## Folder map

| Path | What it is |
|---|---|
| `Prep-Guide.pdf` | Illustrated, printable prep guide: the crew, the steps, and fill-in checklists |
| `BEFORE-YOU-START.md` | The same checklist as plain text, for Claude to read |
| `ONBOARDING.md` | Step-by-step setup for you |
| `SETUP.md` | Instructions for the Claude session that onboards you |
| `crew-config.md` | ALL your settings in one file: titles, locations, rates, quiet hours, sites |
| `career-db\` | Everything true about your career. Resumes are built only from this. |
| `Conductor\` | The conductor, the team rules, the three ledgers and your weekly scorecard |
| `Agent-Mail\` | mail-agent, its drafts and attachments |
| `Agent-Contract-Jobs\`, `Agent-FullTime-Jobs\` | The job agents, their resumes and application records |
| `docs\` | Daily routine, message cheat sheet, FAQ, and `My-AI-job-search-crew.pptx`, a 5-slide show-and-tell deck of a live crew |

Everything is plain Markdown, so you can open any file and see exactly what happened.
