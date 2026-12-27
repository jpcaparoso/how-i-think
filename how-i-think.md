# How I Think

A constitution for a second brain that is run by one person and their AI agents.

This is one Markdown file. Paste it into an AI agent such as Claude Code, Codex or Gemini, and the two of you build a version that fits your life. It describes how to think about the work, not which app to use.

In this file, **the owner** is the person whose brain it is, and **the agent** is any AI that works for them.

**Version 2.0**

## Contents

1. [The idea](#1-the-idea)
2. [Purpose](#2-purpose)
3. [Structure](#3-structure)
4. [Spec (what and why)](#4-spec-what-and-why)
5. [Files (how it works)](#5-files-how-it-works)
6. [Rules](#6-rules)
7. [Workflow](#7-workflow)
8. [Amendments (the full pass)](#8-amendments-the-full-pass)
9. [Tools](#9-tools)
10. [Start here](#10-start-here)
11. [Credits](#11-credits)

## 1. The idea

Most AI setups collect prompts. Prompts are forgotten, repeated and contradicted, and every new chat starts from zero.

A second brain needs what every lasting organization has: a constitution. It says why the organization exists, who does what, which rules always hold, and how the rules themselves change. Projects come and go below it. The constitution stays.

Four ideas carry the whole system:

1. **The work is shared, and the decisions are not.** The owner and the agent can both research, draft, build and test. Only the owner decides what matters and what is finished.
2. **The maker is never the only checker.** Whoever did not make the work verifies it.
3. **Every fact lives in one place.** Everything else points to it.
4. **Rules change from the top down, in one complete pass.** A rule that is changed in one file only soon contradicts the others.

## 2. Purpose

The owner writes this section by hand. Four lines are enough. An example:

1. Do the main work well, and finish it on time.
2. Make useful things that the owner understands well enough to direct.
3. Turn learning into use. Every new skill is applied in a real project.
4. Stay anchored. Projects serve the owner's life, not the other way around.

Below it, the owner adds how they think, so that the agent works the same way. For example: the whole comes before its parts, a figure comes before the text, and one complete proposal is better than many small corrections.

## 3. Structure

A model can only read, think and write. Everything around it that turns it into a useful worker is the **agentic harness**. The second brain is the owner's own layer of that harness.

```mermaid
flowchart TB
  subgraph P["People and agents"]
    direction LR
    O["<b>Owner</b><br/>works, checks,<br/>decides, approves"] -- "goals and approval" --> A["<b>Agent</b><br/>works, checks,<br/>recommends"]
    A -- "proposals and proof" --> O
  end
  subgraph H["Second brain (agentic harness)"]
    direction LR
    I["<b>Instructions</b><br/>purpose, rules, roles"] ~~~ M["<b>Memory</b><br/>projects, decisions"] ~~~ T["<b>Tool registry</b><br/>what the agent may use"]
  end
  C["<b>Categories</b><br/>each holds its projects"]
  P --> H
  H --> C
  style P fill:none,stroke:#888
  style H fill:none,stroke:#888
```

| Part | Holds | Limit |
| --- | --- | --- |
| Instructions | Purpose, structure, rules | Changed only as section 8 describes |
| Memory | Every project, its status and its decisions | Each fact is written once |
| Tool registry | Skills, subagents, connectors, command-line tools, hooks, scheduled tasks | Nothing is added without the owner's approval |

### 3.1 Who does what

| Function | Who | Limit |
| --- | --- | --- |
| Propose projects, ideas and changes | Either | A proposal is not a decision |
| Research, draft, design, build | Either | One main project and one side project |
| Verify | Either, but not the maker alone | Proof is shown |
| Keep the notes | Either | One editor per file at a time |
| Set the purpose, choose projects, accept results | Owner | The agent recommends one option, with the reason |
| Approve spending, publishing and permanent deletion | Owner | The agent never does these alone |

### 3.2 What the agent may do

| Area | Acts alone, then reports | Asks first | Never |
| --- | --- | --- | --- |
| Decisions | Recommend one option | Start, park or close a project | Record a proposal as a decision |
| Notes and rules | Update status, add to logs, finish a rule change the owner asked for | Change a shared rule on its own idea | Rewrite a log |
| Folders | Create files inside a project | Move, rename, reorganize | Delete anything for good |
| Code | Write and test on a copy | Merge and install | Put an untested change into daily use |
| Tools | Search, compare | Install, or give new access | Write a password or key anywhere |
| Messages and posts | Draft | Send, publish, share | Reveal private material |
| Money | Compare and calculate | Buy anything | Store card or bank numbers |

An agent can miss a written rule. A limit that must never be broken also becomes a **hook**, a script that runs every time.

The agent labels each recorded choice: **DECIDED** (the owner said so), **PROPOSED** (suggested, not accepted), **USED** (built on without a stated decision) or **TBD**. It never upgrades a label by itself. This one habit stops an AI from slowly turning its own suggestions into the owner's opinions.

### 3.3 Three levels, three places

The place of a file shows how far it applies.

| Level | True for | Place |
| --- | --- | --- |
| 1. Constitution | Every project | The top folder |
| 2. Category | Every project of one category | The category folder |
| 3. Project | One project | The project folder |

A rule is written once, at the highest level where it is true. If two levels disagree, the higher one wins. For privacy and safety, the stricter rule always wins.

### 3.4 Categories

A category is the reason a project exists. It is not its topic. Each category has its own folder and its own short rulebook, which follows the order of the constitution.

| Category | Reason | Done when |
| --- | --- | --- |
| AI workflow | Serve every other category | It has run for a week without a fix |
| Research | Answer a new question with evidence | The owner can explain every figure without AI |
| Study | Build a skill for later use | The skill has been used in a real project |
| Hardware | Turn a proven idea into a working object | Every requirement has a measured result |
| Software | Make products with code | It works for a new user, on a phone |
| Content | Share what the owner knows or makes | The promised posts are out |
| Ventures | Earn money or build a company | It reaches its target or its stop date |
| Personal | Take care of the owner's own life | The event has passed, and the result is written down |

Rename, merge or remove them. Three categories are a good start.

**Projects overlap, and the rules handle it.** Every project has one home category, which sets its deadline and its meaning of done. Another category can lend its rules to one part. A research project that needs an app follows the software rules for the app only.

## 4. Spec (what and why)

No work is planned before its spec is approved. The owner answers the questions, the agent writes the page, and the owner corrects it. For software, the same page is called a PRD (product requirements document).

| Section | Question |
| --- | --- |
| 1. Problem and users | Who has the problem, and what exists already: use, adapt or build? |
| 2. Goal | What is the one main thing it makes possible? |
| 3. Use cases | Who uses it, for what, and in which situation? |
| 4. Parts | What must exist now, and what can come later? Which examples are good, and why? |
| 5. Acceptance criteria | Which 3 to 5 checks show that it is done? |
| 6. Limits and risks | How much time is it worth, when does it end, and what could go wrong? |
| 7. Out of scope | What will it not do? |
| 8. Open questions | What is not decided yet? |

It says what and why, never how. When the goal changes, the spec changes before the work.

## 5. Files (how it works)

```
second-brain/
  constitution.md          this file, adapted
  me.md                    who the owner is (private)
  AGENTS.md / CLAUDE.md    short, and points to the constitution
  registry.md              one row per project
  tools.md                 the tool registry
  projects/
    <category>/
      <category>_rules.md  rules and procedures of that category
      <project>/
        spec.md            what and why
        state.md           status, decisions, open questions
        log.md             what happened and when, only added to
```

**What changes often gets its own file.** The constitution holds what changes rarely and only points to the rest.

| Document | Contains | Changes |
| --- | --- | --- |
| Constitution | Purpose, structure, rules and workflow | Rarely |
| `me.md` | What is true about the owner in every project: background, how they work, their limits | Rarely |
| Category rulebook | What is true for one category only | Sometimes |
| `tools.md` | Every tool, and what it may do | With each tool |
| `registry.md` | The address list: one row per project, with its category, folder and status | When a project starts, moves or closes |
| `spec.md` | What is made, for whom and why | When the goal changes |
| `state.md` | A short *Now* block first (status, next deadline, next step), then decisions and open questions | Every session |
| `log.md` | What happened, and when | Every session |

### 5.1 Where the owner and the agent meet

The owner should not have to edit Markdown files. They comment on a page that is easy to read, and the agent works from the files.

```mermaid
flowchart LR
  I["<b>Interface</b><br/>pages where the owner<br/>comments and approves"] -- "the agent copies an<br/>approved change" --> F["<b>Files</b><br/>rules, specs,<br/>states and logs"]
  G["<b>Version control</b><br/>the original<br/>of all code"] -- "the agent installs an<br/>approved version" --> F
  F -- "status and dates" --> D["<b>Dashboard</b><br/>all projects<br/>at a glance"]
```

1. **Each document has one original.** If the page is the original, the file is its copy. The page is changed first, and the file in the same session. Nothing keeps them equal by itself.
2. **Code has one original,** kept in version control such as GitHub. A program in use is an installed copy. Nobody edits it directly, and the notes say which version is installed.
3. **A project folder is made only after the owner decides to start it.**
4. **A small setup needs no pages.** Until the files become hard to read, the files are the interface.

### 5.2 The layers

A second brain has the same layers as a software product. When something fails, the first question is which layer it is in.

| Layer | In a second brain | Main rule |
| --- | --- | --- |
| Frontend (what the owner sees) | Pages and dashboard | Every document has a place to comment |
| Backend (what does the work) | Agents, skills, hooks, scripts | Only the access the job needs |
| Database (what is remembered) | Files, version control, records | One original. A copy is replaced, never edited |
| Infrastructure (what it runs on) | Computers and services | It is known what stops when one of them is off |
| Security (who may see or change what) | Permissions | Private material stays private |
| Testing (proof that it works) | The verify step | The maker is never the only checker |
| Monitoring (a failure is noticed) | Reviews and warnings | A stopped script says so |

## 6. Rules

1. **One row, one category, one status.** Every project is in the registry as active, waiting, parked or closed.
2. **One main project and one side project.** Everything else waits.
3. **Dates set by other people come first.**
4. **No project starts without a spec and an end date.** A parked project has a note on what restarts it.
5. **Search comes before building.** The result is a choice: use, adapt or build.
6. **Original sources stay untouched.** Notes summarize them and link back. When two sources disagree, the conflict is written down.
7. **Done needs proof:** a test, a screenshot or a measurement, and a note on what was not tested.
8. **Every active project gets one next step and a date each week.** After two weeks without progress, it is made smaller or parked.
9. **Every project is closed properly.** The final version is saved, and up to three lessons are written.
10. **Private material stays private.** It never enters a web search, an outside tool or anything public.
11. **A change to a rule or the structure goes through one full pass** (section 8). It is never made at one level alone.
12. **Important data has a dated backup in another place,** and one restore has been tried.

## 7. Workflow

```mermaid
flowchart TB
  subgraph R1["Decide"]
    direction LR
    S1["1 Intake"] --> S2["2 Spec"] --> G1{{"Start it?"}}
  end
  subgraph R2["Make"]
    direction LR
    S3["3 Plan"] --> S4["4 Build"] --> S5["5 Verify"] --> G2{{"Accept it?"}}
  end
  subgraph R3["Finish"]
    direction LR
    S6["6 Release and review"] --> G3{{"What next?"}}
  end
  R1 -- "go" --> R2
  R2 -- "yes" --> R3
  style R1 fill:none,stroke:#888
  style R2 fill:none,stroke:#888
  style R3 fill:none,stroke:#888
```

The six-sided boxes are approval gates, where the owner decides:

- **Start it?** Go, not now, or drop.
- **Accept it?** Yes, or what is wrong, and the work returns to Build.
- **What next?** Continue (back to Plan), park, or close.

| Step | What happens | Result |
| --- | --- | --- |
| 1. Intake | An idea is saved the moment it appears. Nothing is built | One line on why it matters |
| 2. Spec | The questions in section 4 are answered. The agent searches for what exists | An approved spec |
| 3. Plan | The work is cut to the smallest useful version. The riskiest part comes first | Parts, each with a check and a way back |
| 4. Build | One part at a time, on a copy | Something the owner can try |
| 5. Verify | The one who did not make it tests it against the spec | Proof |
| 6. Release and review | It is published, submitted or put into use | The final version and the lessons |

Work that fails verification returns to Build. Work that keeps failing returns to the spec.

**Size decides how much of this applies.** The smaller size applies when in doubt.

| Size | Test | Requirement |
| --- | --- | --- |
| Small | One sentence describes it, and it is easy to undo | Ask, build, verify, one line in the log |
| Medium | Several parts, or an unclear method | A short spec in the chat, then the six steps |
| Large | New, public, expensive, or it affects other people | A full page, a folder and a registry row |

**The rhythm keeps it alive.**

| When | What happens |
| --- | --- |
| Start of work | The agent reads the *Now* block and reports |
| End of work | It records what changed and what was decided |
| Weekly | Every project gets a next step, or is made smaller or parked |
| Monthly | The agent lists errors, skipped rules and unused tools. It fixes nothing without approval |

## 8. Amendments (the full pass)

A change to the constitution, a rulebook or the folders is made in one full pass, from the top level down. A change to one project needs no pass and stays in its files.

```mermaid
flowchart LR
  A["<b>1 Collect</b><br/>all comments<br/>and requests"] --> B["<b>2 Check</b><br/>from the top<br/>level down"] --> C["<b>3 Write</b><br/>one complete<br/>package"] --> G{{"<b>Approved?</b><br/>the owner asked for it<br/>or accepts it"}} -- "yes" --> D["<b>4 Apply</b><br/>everywhere, in<br/>one session"] --> E["<b>5 Compare</b><br/>and write<br/>the log"]
```

| Step | What is done |
| --- | --- |
| 1. Collect | Every comment and request goes into one list |
| 2. Check | **Level:** is it true for every project, one category or one project?<br>**Downward:** which rulebooks, projects, skills and scripts does it reach?<br>**Upward:** does it show that a higher rule is wrong or missing?<br>**Overlap:** what repeats it, contradicts it or becomes unnecessary? |
| 3. Write | One package holds the new text, the files that change, what could break and the way back |
| 4. Apply | First a dated copy, then every file from the top level down |
| 5. Compare | Pages and files match, and the scripts still run. One log entry names the decision |

1. **The agent finishes a pass alone when the owner asked for the change,** and reports once at the end. A change that the agent proposes waits for the owner.
2. **The owner always approves first:** a new purpose or priority, permanent deletion, spending, and anything public.
3. **There is one pass at a time.** Nothing is applied before the package is complete.
4. **Lists need no pass.** The registry, tool list, states and logs are updated during normal work.
5. **A new rule needs a reason:** the same mistake happened twice, or the owner asks for it. A rule that is repeatedly skipped is shortened or removed.
6. **A file shows only its version and date at the top.** Its history is in the log.

## 9. Tools

1. **One job has one tool.** A new tool replaces the old one.
2. **Least privilege.** A tool gets only the access its job needs.
3. **Nothing is installed before a project needs it.** Until then, it is a line in a list.
4. **A job done by hand three times becomes a candidate for a skill.**
5. **A tool unused for three months is marked for removal.**

## 10. Start here

Paste this to the agent, together with this file:

> Read `how-i-think.md`. Interview me, one question at a time, about my purpose, my current projects and what you must never do. Then propose my own `constitution.md`, `me.md` and `registry.md`. Label everything I have not said myself as PROPOSED. Create no files until I approve.

Keep the first version to one page. Rules earn their place by preventing a mistake that really happened.

## 11. Credits

- [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy: sources that stay untouched, notes that the AI maintains, one file of rules, and the format of an idea file to give to an agent.
- [second-brain-skill](https://github.com/ChavesLiu/second-brain-skill) by ChavesLiu: health checks for notes.
- [COG second brain](https://github.com/huytieu/COG-second-brain) by huytieu: one set of rules for several agents.
- [obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) by eugeniughelbur: checks that only report, and logs that are only added to.
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices.md) by Anthropic: checks that pass or fail, and specs written by interview.
- [Shape Up](https://basecamp.com/shapeup/1.5-chapter-06) by Basecamp: a brief that names the problem, the time it is worth and what is left out.
- [Spec Kit](https://github.github.com/spec-kit/) by GitHub: specify, plan, then build.
