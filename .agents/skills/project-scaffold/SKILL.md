---
name: "project-scaffold"
description: "Start a new project: ask the open questions, show the answers for approval, then make its folder, state file, log and registry row. Makes folders and files: offer it in one line, and start only after the user's yes or on /project-scaffold."
---

> First read `.agents/skills/skill_rules.md`.

# Project scaffold

Goal: a new project has an agreed purpose and the files to work from.

## Sample prompt

```
/project-scaffold
A small web page that shows my cycling routes on a map, for me and a few friends, done by the end of March. I do not know yet whether it needs a login, so ask me.
```

## Rules

- Adds: the questions and the form of the files below.
- Overrides: none. Nothing is created before I say yes.

## Steps

1. **Check the size** (`my-digital-brain/02_workflow.md`, Table W-1). Small work that is easy to undo needs no folder. Say so, and go on only if I want one.
2. **Read what I gave you** first, such as an assignment sheet. Then ask in one message only for what is missing:
   - the four questions: why, what comes out, when is it done, by when;
   - the home category, with a proposal (`my-digital-brain/01_constitution.md`, Table 2);
   - a short prefix in lowercase, with a proposal. It stands in front of every file name;
   - the work folder for slides, data or code, if there is one.
   For software, and for anything public or costly, use the long spec (`my-digital-brain/02_workflow.md`, section 1.1).
3. **Search before building** (constitution, rule 5), and say in one line what exists already.
4. **Show the answers** in a few lines, name the other active projects, and ask: “Start it?”
5. **After my yes, make the files** in `projects/<NN category>/<NN name>/`. NN is the next free number. The sample in `projects/00 ai workflow/` shows how both files look when they are filled in.
   - `<prefix>_state.md`, from the template below. What is not known yet is TBD. A section that the project does not need is left out.
   - `<prefix>_log.md`, with the first entry: project started, and what was agreed.
   - If the category has no rulebook yet, do not write one now. Say that `my-digital-brain/02_workflow.md`, section 5.1, has the template.
6. **Add the row** to `projects_registry.md`, section 3.

### Template of the state file

```
# <prefix>_state.md

Last updated: YYYY-MM-DD HH:MM | Status: v0.1 (project started)
Labels: DECIDED (I said so), PROPOSED (not accepted yet), USED (I built on it without saying so), TBD.

## Now
- Status:
- Next deadline:
- Next step:
- Last session:
- Open decisions:

## Open items
Checked: YYYY-MM-DD HH:MM
- [ ] O1 | due YYYY-MM-DD | <text>

## 1. Why and what
- Why:
- What comes out, and what is left out:
- Done when:
- By when:

## 2. Deliverables
| ID | Deliverable | Due | Done when | State |
| --- | --- | --- | --- | --- |

## 3. Context
Work folder, files to read first, people, and rules that are true only here.

## 4. Decisions
| ID | Decision | Date | Label |
| --- | --- | --- | --- |

## 5. Lessons and findings

## 6. Open questions
```

## Report

The new files, the registry row, the deliverables with their dates, and the first next step.
