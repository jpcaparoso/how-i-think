---
name: "start-session"
description: "Start a work session in one project: read its Now block and say in 30 seconds where it stands, what is due, what is open and what comes next. Use it when the user wants to start or continue work on a project, or asks where a project stands. It changes nothing."
---

> First read `.agents/skills/skill_rules.md`.

# Start session

Goal: a brief that I can read in 30 seconds. Then the work starts.

## Sample prompt

```
/start-session
I want to go on with the course paper. I have two hours, and nothing else is due before Monday.
```

## Rules

- Adds: the form of the brief.
- Overrides: none. This skill reads and changes no file.

## Steps

1. **Find the project** in `projects_registry.md`, section 3. If I named none and several are active, ask which one. On `/start-session all`, read only the `## Now` block of every project that is not closed, and give one table: project, last session, next deadline, next step. Then stop.
2. **Read little:** the `## Now` block and `## Open items` of `<prefix>_state.md`, then the last entry of `<prefix>_log.md`. Read other sections only if the next step needs them, and of the category rulebook only the part that it needs.
3. **Check the date** with the clock of the computer, and count the days to each deadline.
4. **Look for a contradiction:** a deadline that has passed, a log entry that is newer than the `## Now` block, or a file that I changed after the last session. Name it, and do not repair it.
5. **Give the brief.** If I named another goal in my message, the next step follows my goal.

## Report

**<Project>, last session <date>**

- **Where we stopped:** one or two sentences.
- **Step:** Agree, Make, Check or Finish (`my-digital-brain/02_workflow.md`, section 2).
- **Deadlines:** each one with the days left. Mark what is due within 48 hours.
- **Open:** up to five items. Labels such as PROPOSED stay as they are.
- **Next step:** one, with the reason if there are several.

Ask one question only if the answer changes what comes first. Say only what the files say. If a file is missing, say so and never fill the gap from memory.
