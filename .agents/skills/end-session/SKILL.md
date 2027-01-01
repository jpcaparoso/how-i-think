---
name: "end-session"
description: "End a work session: write what changed, what was decided and the proof into the state file and the log of the project. Changes several files: offer it in one line when work ends unsaved, and start only after the user's yes or on /end-session."
---

> First read `.agents/skills/skill_rules.md`.

# End session

Goal: the next session, or another agent, can go on from the state file alone.

## Sample prompt

```
/end-session
The first chapter is finished, and I read it once. The new title was only an idea, I have not decided it.
```

## Rules

- Adds: what is collected, and the form of the `## Now` block.
- Overrides: none.

## Steps

1. **Collect** from the whole chat:
   - **Decisions,** each with the next number (D1, D2). DECIDED only if I said so. What the agent suggested stays PROPOSED. What I built on without saying so is USED.
   - **Lessons** (L1, L2): what went wrong or was found out.
   - **Progress:** deliverables, versions, dates. Never move a date that I did not agree to.
   - **Proof** for each finished item: the test, the measurement or the check, and what was not tested. Without proof, write “finished, not verified”.
   - **About me:** something that helps in every project goes as one dated line into `my-digital-brain/03_me.md`, section 7. Tell me.
   - **Tools:** one that was added, changed or removed goes into `my-digital-brain/04_tools.md`.
2. **Read each file again** right before changing it, and change only what is different.
3. **State file:** correct the sections in place, take answered questions out, and write the `## Now` block new:

   ```
   ## Now
   - Status: <active, waiting, parked or closed>, <where things stand>
   - Next deadline: <YYYY-MM-DD>, <what>   (or "none")
   - Next step: <You or Claude>: <one concrete step>
   - Last session: <YYYY-MM-DD>, <one line>
   - Open decisions: <number> (<the most important ones>)
   ```

4. **Open items:** add the new ones, move the closed ones into the log entry, and renew `Checked:`. Numbers are never used twice.
5. **Log:** add one entry at the end. Older entries are never changed.

   ```
   ## [YYYY-MM-DD HH:MM] session | <title>
   - <what changed, with the numbers of the decisions and the proof>
   ```

6. **Registry:** change the row only if the project got another status or folder. A project is closed only when I say so. Then write up to three lessons first.
7. **A rule that I changed** reaches all its files in one full pass (`my-digital-brain/02_workflow.md`, section 5). If that is not finished, list what is left.

Explanations and advice of the agent are not facts about the project. They are not recorded as such.

## Report

One line for each changed file, then what I have to confirm, what has no proof, and the next step.
