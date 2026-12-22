# Message cheat sheet

The agents talk to each other in short keyword messages, always through the conductor.
You'll see them in the sessions; this is what they mean. Full list: `Conductor\TEAM-RULES.md`.

| Message | Plain English |
|---|---|
| `CLAIM-JOB: Acme \| PM \| <link>` | "I found this job. Has anyone touched it?" |
| `GO <id>` / `STOP <id>: <why>` | "Go ahead." / "No: already done or someone has it." |
| `APPLIED` / `SKIPPED` | "Done." / "Not applying, here's why." |
| `CLAIM-EMAIL` | "This email needs a reply. Can I draft it?" |
| `DRAFTED` / `SENT` | "Draft is in your Gmail." / "I see you sent it." |
| `NEED-CODE` / `CHROME-NEEDS-YOU` | "You need to type a code or tick a CAPTCHA in my tab." |
| `ASK-OWNER` | "Only you can answer this." (In test stage, also "ready to submit, OK?") |
| `OUTCOME` | "A company replied: rejected, screen, interview, offer or RTR." |
| `ANSWER R-12: "..."` | The conductor passing on your exact words |
| `TASK R-12` / `RESULT R-12` | Work handed out / work done |
| `STATUS` | A heartbeat: what the agent did this run |
| `NO-REPLY` | "This email needs no reply, and here's the allowed reason." |
| `STATUS: QUEUED` | "This reply needs a file, but attaching is broken. It waits." |
| `STATUS: UNANSWERED` | The daily check for real people still waiting on a reply |
| `RESTART-LOOP` | "Check your schedule is running." |
