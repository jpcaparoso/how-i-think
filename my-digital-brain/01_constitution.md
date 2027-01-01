# constitution.md: My Digital Brain

**Version 4.1**. The purpose, structure and core rules of every project. “I” is the owner. “Agents” are the AI agents that work for me, such as Claude and Gemini.

How the work is done is in `02_workflow.md`. Where everything is, is in `projects_registry.md`. The structure follows two public examples: [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) for the memory, and [icm-architect](https://github.com/RinDig/icm-architect) for the folders. My own experience decides, and the examples are the check.

## 1. Purpose

My Digital Brain exists to (an example, replace it with your own):

1. **Do my main work well,** and finish it on time.
2. **Make useful products** that I understand well enough to direct.
3. **Turn learning into use.** I apply every new skill in a real project.
4. **Keep me anchored.** My projects serve my life and beliefs, not the other way around.

It follows the way I think (also an example):

1. **The whole comes first, then its parts,** when something is explained or designed.
2. **Rules move both ways,** depending on the situation. What works in one project can move up, and what I decide for everything moves down. How this is done is in `02_workflow.md`, section 5.
3. **One thing, one place.** Everything else points to it.
4. **Seen before read.** A figure or a table comes before the details. A figure reads from left to right or from top to bottom.
5. **Compact and direct.** The standard term comes first, then my own word.

## 2. Structure

```mermaid
flowchart TB
  ME["<b>Me</b><br/>decide and approve"] <-- "goals, proposals, proof" --> A["<b>AI agents</b><br/>Claude, Gemini, etc.<br/>work and check"]
  ME --- H
  A --- H
  subgraph H["My Digital Brain"]
    direction LR
    I["<b>1 Instructions</b><br/>01_constitution.md<br/>02_workflow.md<br/>03_me.md<br/>category rulebooks"] ~~~ M["<b>2 Memory</b><br/>projects_registry.md<br/>of each project:<br/>state file with its spec,<br/>log, discussions"] ~~~ T["<b>3 Agents and tools</b><br/>04_tools.md<br/>.agents, .claude<br/>CLAUDE.md, GEMINI.md, AGENTS.md"]
  end
```

**Figure 1.** Structure of My Digital Brain

### 2.1 Who does what

Agents propose, research, build, check and keep the notes. Any agent can take the place of another, and the maker is never the only one who checks. I set the purpose, choose the projects, accept the results, and approve spending, publishing and permanent deletion. What an agent may do alone is in `04_tools.md`, section 2.

### 2.2 Levels

**Table 1.** Levels of the rules

| Level | True for | Place |
| --- | --- | --- |
| 1. Constitution | Every project | `my-digital-brain/` |
| 2. Category | Every project of one category | `<category>_rules.md` in the category folder |
| 3. Project | One project | State file of the project |

A rule is written once, at the lowest level that fits. I decide whether it moves up. If two levels disagree, the higher one wins. For privacy, law and safety, the stricter rule always wins.

### 2.3 Categories

**Table 2.** Categories. Eight as an example; two or three are a good start

| Category | Purpose | Also applies to a part with |
| --- | --- | --- |
| AI Workflow | Serve every other category | A new skill, subagent, hook or scheduled task |
| Research | Answer a new question with evidence | A research question, a literature review or a conclusion |
| Study | Learn from courses, books and lectures |  |
| HW Production | Turn a proven idea into working hardware | A circuit, a board or a hardware test |
| SW Development | Make products with code | A script, an app or a website |
| Content Creation | Share what I know or make | A post, a video or a public page |
| Ventures | Earn money or build a company | A price, a sale or a payment from others |
| Personal | Take care of my own life |  |

Every project has one home category, which sets its priority and wins a conflict. Other categories lend rules to a part, and the registry names them under “Also follows”. A part with its own result becomes its own project.

## 3. Rules

1. **One row, one home category, one status.** Every project is in the registry as active, waiting, parked or closed.
2. **One main project, and as many side projects as I can manage.** A side project can come from any category.
3. **An agreed date is a hard deadline.** I can extend it when the situation needs it, and the new date and the reason are written down. An agent never moves a date alone. If two dates collide, the agent shows both and I decide.
4. **A project starts when it is clear why it exists and what comes out of it.** The end date is added as soon as it is known. A parked project has a note on what restarts it.
5. **Search comes before building.** My saved links, GitHub and the web are searched first. The result is a choice to use, adapt or build.
6. **Finished work and original sources stay untouched.** This covers original data, published papers, and everything that I have submitted or presented. A revision is a new version, and it is submitted or presented again. When two sources disagree, the conflict is written down.
7. **What counts as done is agreed for each deliverable,** because it depends on the project. At the end, the agent shows the result and says what was not tested.
8. **Every active project gets one next step and a date each Friday.** After two Fridays without progress, it is made smaller or parked.
9. **Every project is closed properly.** The final version is saved, up to three lessons are written, and the registry is updated.
10. **Private material stays private,** such as the material of an employer, a lab or a partner. It never enters a web search, an outside tool or anything public.
11. **A change that reaches several files is made in one full pass** (`02_workflow.md`, section 5), so that no file is left behind.
12. **Important data has a dated backup in another place,** and one restore has been tried.
13. **An answer is final before it is sent.** While a check runs, the agent says only that it is still checking. A mistake found after sending is corrected openly.
