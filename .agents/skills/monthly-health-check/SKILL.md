---
name: "monthly-health-check"
description: "Monthly check of all notes for errors, contradictions and unused rules. It only reports and repairs nothing. Long run: start only on its schedule, on /monthly-health-check, or after the user's yes."
---

> First read `.agents/skills/skill_rules.md`.

# Monthly health check

Goal: errors in the notes are found before I rely on them, and the system stays small. This skill finds and proposes. It repairs nothing.

## Sample prompt

```
/monthly-health-check
Look most closely at rules that no session used this month. I would rather cut than add. At most five proposals.
```

## Rules

- Adds: the checks below.
- Overrides: section 3 of the shared rules. It reads more, closed projects included, but lists no work folder completely. It writes only the report and one line in the log.

## Steps

1. **Files**
   - Every registry row has its folder and its state file, and every project folder has its row.
   - Every link and every path in the md files leads to something.
   - No file is over the size in `my-digital-brain/02_workflow.md`, section 4, and none is a double of another.
   - Open questions, PROPOSED items and `[VERIFY]` marks that are older than three weeks.
   - Every skill in `.agents/skills/` stands in `my-digital-brain/04_tools.md`, section 3, and has its pointer in `.claude/skills/`, if Claude Code is used.
2. **Knowledge**
   - The same value, date or decision is different in two files.
   - A newer source or decision replaced a statement, but the old line still stands.
   - An important topic appears in several files and has no page of its own.
   - A value has no source.
3. **Private material:** nothing from `03_me.md`, and no password or key, stands in a file that is shared or public.
4. **Rules and tools**
   - Rules that no session used, that repeat each other, or that can be shorter.
   - Steps that were done by hand three times: a candidate for a skill.
   - Each tool in `my-digital-brain/04_tools.md`: keep, fix or remove. Unused for three months means remove.
5. **Newer ideas,** only if I ask for it: at most five web searches with general words, original sources first. Nothing is installed.

## Report

Write `projects/00 ai workflow/aiwf_health_check_YYYY-MM.md`:

1. A summary of three lines.
2. One table: check, project, what was found, proposed repair.
3. At most five improvements, each with its cost and marked PROPOSED.

Add one line to `aiwf_log.md`: `## [YYYY-MM-DD HH:MM] lint | health check: <n> findings, <m> proposals`. Tell me the summary and the most urgent finding. The repairs start after I chose them.
