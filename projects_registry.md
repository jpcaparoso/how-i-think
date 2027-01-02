# projects_registry.md

**Version 2.1**. The map of My Digital Brain: where to start, where everything is, and one row for each project. “I” is the owner.

## 1. Where to start

1. **The rules:** `my-digital-brain/01_constitution.md`, and `03_me.md` for who I am.
2. **The project:** its row in section 3.
3. **The rulebook of its category,** `<category>_rules.md`, and of any category under “Also follows”.
4. **The `## Now` block** of its state file. If needed, also the end of its log.

An agent reads short parts, not whole files, and never lists large folders completely.

## 2. Where everything is

```
README.md, SETUP.md           what this is, and how it becomes yours
CLAUDE.md, GEMINI.md, AGENTS.md
                              only point to the files below
projects_registry.md          this map
my-digital-brain/
  01_constitution.md          purpose, structure and rules
  02_workflow.md              starting, working, sessions and memory, editing, how a rule changes
  03_me.md                    who I am (private)
  04_tools.md                 agents, tools and permissions
.agents/skills/               the skills, and skill_rules.md
.claude/skills/               pointers, so that Claude Code finds the skills
projects/<category>/          <category>_rules.md, then one folder for each project
projects/00 ai workflow/      ai_workflow_rules.md: a finished rulebook as an example
                              aiwf_state.md, aiwf_log.md: the first project, filled in as a sample
```

Work files, such as slides, data and PDFs, stay outside, in a work folder that the registry names. Code has its original in version control, such as GitHub.

## 3. Projects

What is happening in a project is in its `## Now` block, never here.

**Status:** active (work goes on), waiting (for a date, a grade or another person), parked (no work until I say so), closed (finished, kept as reference).

| Project | Prefix | Home category | Also follows | md folder | Work folder | Status |
| --- | --- | --- | --- | --- | --- | --- |
| My Digital Brain (this folder) | `aiwf` | AI Workflow | — | `projects/00 ai workflow/` | — | active |

Two made-up rows, to show other kinds of projects. Their folders do not exist:

| Project | Prefix | Home category | Also follows | md folder | Work folder | Status |
| --- | --- | --- | --- | --- | --- | --- |
| *Example:* course paper on solar cells | `solar` | Study | Research | `projects/02 study/01 solar paper/` | `Documents/solar paper/` | active |
| *Example:* recipe website | `recipes` | SW Development | Content Creation | `projects/04 sw development/01 recipes/` | its GitHub repo | parked |

If an older note names an old path, this list wins.

## 4. Files of a project

| File | Holds |
| --- | --- |
| `<prefix>_state.md` | What is true now: `## Now` block (up to 10 lines: status, next deadline, next step, last session, open decisions), `## Open items`, the answers to the four questions, deliverables, decisions, findings and open questions |
| `<prefix>_log.md` | What happened. Entries are only added |
| `discussions/` | Talks, plans, knowledge pages and ideas (`02_workflow.md`, section 3.2) |
| `<prefix>_sources.md` | Cited sources, if there are many |
| `<prefix>_archive.md` | Closed items moved out of the state file |

1. **A folder is made only after I decide to start,** together with its row, in the folder of its home category.
2. **A new file that serves every project** gets a place in section 2 in the same session.
