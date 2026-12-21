# Your career database

This folder is the single source of truth about you. Every line on every resume the agents
build must trace back to something here, so the more complete and honest it is, the better
the applications. The setup session (ONBOARDING.md, step 3) helps you fill it in from your
existing resume.

| File | What goes in it |
|---|---|
| `profile.md` | Contact details for applications, headline, summary, education, certifications |
| `roles\<employer>.md` | One file per job: dates, title, team size, budget, what you did, results with numbers |
| `application-facts.md` | Standard answers to form questions, plus every answer you give the agents later |
| `voice.md` | How you write: words you like, words you never use, tone for recruiters |
| `resumes\` | Your base resume (.docx) and any variants (general, AI-focused, director...) |

Rules the agents follow:
- Never invent a skill, certification, title, date or number that isn't here.
- If a job needs something that isn't here, they skip it or ask you; they don't stretch.
- Anything marked `CONFIDENTIAL` stays off resumes and out of emails.
