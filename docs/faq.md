# FAQ and troubleshooting

**I finished setup. How do I make it start applying?** It already does, carefully: the crew
starts in test stage, so each job agent fills up to 5 applications and asks you before
submitting each one. When those look right, tell the conductor `move to light`.

**How do I know it's working?** Ask the conductor `how are we doing?` It compares each week
with the week before and with your numbers from before the crew: applications, responses,
screens, interviews, offers. After about 4 weeks it also shows which sites and kinds of
postings get responses.

**Am I using too much of my plan?** Check menu > Settings > Usage. If the weekly % gets high,
tell the conductor `move to light`, or turn a site off in crew-config.md.

**Setup asked me something my resume already says.** Tell it "it's in my resume". It should
read the resume first; that's a bug worth reporting to whoever gave you the kit.

**An agent went quiet.** Open its session and type `restart your loop`. If the app was closed
or the computer slept, loops pause; they resume when the app is open again.

**Two agents worked the same job / two drafts for one email.** Tell the conductor. It shows
you both with IDs and lets you decide; nothing is deleted on its own.

**A connector says "rate limited".** Normal. The agent tries once per run and carries on with
other sites.

**The agent wants to create an account on a job site.** It asks once, with a summary of the
terms. Your yes covers that one site. You type the password.

**A recruiter asks for my SSN, date of birth or ID up front.** mail-agent marks it RED and
won't draft. Legitimate firms collect those later through a secure onboarding portal; you
decide whether to reply and what to share.

**Can it send emails for me?** No, by design. Every reply waits in your drafts.

**It applied with something I don't want on my resume.** Fix it in `career-db\` (or mark the
item CONFIDENTIAL). Every future resume is built from there.

**I want only one job lane.** Set the other lane to `off` in crew-config.md and don't start
that session.

**How much does it cost?** Your Claude plan, plus any paid job site you choose to use.

**Is my data shared?** The files stay in your folder. Agents only use the connectors and sites
you turned on.
