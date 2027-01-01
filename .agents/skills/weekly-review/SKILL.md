---
name: "weekly-review"
description: "Weekly review of all projects: what moved, what is due, what is stuck, then one next step and a date for each. Changes many files: start only on its schedule, on /weekly-review, or after the user's yes."
---

> First read `.agents/skills/skill_rules.md`.

# Weekly review

Goal: every active project has a true state, one next step and a date, and I know what matters next week.

## Sample prompt

```
/weekly-review
The homework was handed in on Wednesday. I am away on Saturday, so plan at most two things for the weekend.
```

## Rules

- Adds: the brief and the questions below.
- Overrides: on a schedule nobody is watching. Then skip step 3, change no state file, and put everything that only I can answer into the report.

## Steps

1. **Read** `projects_registry.md`, then for each project that is not closed the `## Now` block, the deliverables and the log entries since the last review. Never read whole files.
2. **Brief me** in one table, grouped by category: project, what moved this week, next deadline with the days left, next step. Below it, only the lists that are not empty:
   - **Passed:** a deadline has passed, and no file says what happened.
   - **Contradictions:** the registry, the `## Now` block and the log say different things.
   - **Quiet:** active, but nothing happened this week. After two such weeks, propose to make the project smaller or to park it.
   - **Missing:** an active project without a next step or a date.
   - **Next 7 days:** every deadline.
3. **Ask** once, at most four questions, and only what the files do not answer.
4. **Update** with what I said and with plain facts: the `## Now` block, the deliverables and the open items of each project with news, one log entry for each of them, and the status word in the registry. A date moves only if I agreed.
5. **Write one entry** into `projects/00 ai workflow/aiwf_log.md`. The next review starts from it:

   ```
   ## [YYYY-MM-DD HH:MM] weekly | week of <Monday>
   - <project>: <one line, only if it moved or changed its status>
   - Next week: <the three most important steps>
   ```

Changes of rules and structure are not part of this review. List them, and do them in a full pass.

## Report

The changed files, what is still unknown, the three most important steps of next week, and the first step for Monday.
