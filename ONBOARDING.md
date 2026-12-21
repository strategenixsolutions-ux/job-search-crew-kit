# Onboarding: get your own job-search crew running

About an hour, most of it filling in your career details once. A Claude session walks you
through it, so you don't need to edit files by hand.

**First, open `Prep-Guide.pdf`, print it, and fill it in.** It lists everything setup will ask
for, so you're not hunting for details mid-setup. (`BEFORE-YOU-START.md` is the same list as
plain text.)

## What you need
- **Claude desktop app** (Windows or Mac), **Code tab**, on a paid plan (Pro or Max). The
  agents run on scheduled loops, which need a paid plan and the app left open.
- **A Gmail account for the job search.** A dedicated one keeps job mail separate.
- **Google Chrome** with the **Claude in Chrome** extension. Best in its own Chrome profile.
- Your **current resume** (.docx or .pdf).
- Optional: accounts on LinkedIn, Dice, FlexJobs, HiringCafe; the Indeed, Dice and
  ZipRecruiter connectors in Claude.

## Tips for talking to Claude
- **Talk instead of type.** Click the microphone in the message box and just speak.
- **Ask for baby steps.** Say: "I've never done this. One step at a time, in plain words."
  If an answer is too long, say "shorter" or "explain that more simply".
- **Skip and come back.** Say "skip, come back to this later". The conductor reminds you.
- **Make it a two-way conversation.** Ask "what am I missing, based on my resume?"
- **Code, not Chat.** The Chat and Code tabs sit side by side at the top of the app. The crew
  lives in Code. You never need a terminal or PowerShell window.

## Step 1: put the kit somewhere permanent
Unzip to a folder you'll keep, for example `Documents\JobCrew`. Don't run it from Downloads,
and don't put it inside another folder that has its own CLAUDE.md file.

## Step 2: turn on the connectors and Chrome
1. In the Claude app: Settings > Connectors. Turn on **Gmail** (required). Turn on any of
   **Indeed, Dice, ZipRecruiter, Microsoft 365** you want. Sign in when asked.
2. Open Chrome, click the Claude extension icon (pin it from the puzzle-piece menu), go
   through its intro screens, and check that it shows you signed in. Installed is not enough:
   it must be signed in.

## Step 3: let the setup session onboard you
1. In the Code tab, start a new session in your kit folder (the top folder, where this file is).
2. Type: `Read SETUP.md and walk me through it.`
3. Answer its questions. It will:
   - check your connectors and Chrome,
   - read your resume, build your career database in `career-db\`, and suggest anything you
     may have left off,
   - fill in `crew-config.md` (titles, locations, rates, quiet hours) without re-asking what
     your resume already says,
   - learn your writing voice from a few of your sent emails (only with your yes),
   - record your starting numbers so you can measure progress.

## Step 4: start the crew
The setup session walks you through this one session at a time. For reference: create four
sessions, each opened on its own folder, and name them exactly as below (click a session's
name in the sidebar to rename it; the agents find each other by name). Start
**conductor first**:

| Session name | Folder |
|---|---|
| conductor | `Conductor` |
| mail-agent | `Agent-Mail` |
| jobs-contract | `Agent-Contract-Jobs` (only if you want contract work) |
| jobs-fulltime | `Agent-FullTime-Jobs` (only if you want full-time work) |

In each, first message: `Read your CLAUDE.md and start.`
Then: in conductor `start your health check`; in each worker `start your loop`.

## Step 5: go live in stages ("pressing go")
The crew starts in **test** stage: each job agent applies to at most 5 jobs and stops before
the final Submit, so you can look at the form in its Chrome tab and say yes. Watch the first
few closely.
- Happy with the test applications? Tell the conductor `move to light`: searches and
  applications twice a day.
- After a week with no surprises and usage comfortable: `move to full` (hourly).

## Step 6: keep an eye on usage
Your plan has a weekly limit and a shorter 5-hour limit. Check it in the Claude app:
menu (top left) > Settings > Usage. Note the weekly % right after setup. The conductor asks for
it each Monday and suggests slowing down if you're running hot.

## Step 7: day to day
Talk only to **conductor**. Start each day with `what's waiting on me?` Once a week ask
`how are we doing?` See `docs\daily-routine.md`.

## Ground rules you're agreeing to
- **Nothing is sent without you.** Replies land in your Gmail drafts; you review and send.
- **You type every password and code, and solve every CAPTCHA.** The agents stop and ask.
- **Applications are honest.** Agents only claim what's in your career database.
- **The app must stay open** for the loops to run, and loops expire after 30 days (the
  conductor reminds the agents to renew them).

## Costs
- Your Claude plan. Several agents looping all day use a lot of it; Max is more comfortable.
  The go-live stages let you see what your plan can handle before going hourly.
- Optional paid job sites (e.g. FlexJobs), only if you turn them on.

## If something goes wrong
See `docs\faq.md`.
