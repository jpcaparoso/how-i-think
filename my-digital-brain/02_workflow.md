# workflow.md: how the work is done

**Version 2.1**. For every project and every category. “I” is the owner. The core rules are in `01_constitution.md`.

## 1. Starting a project

Every project answers four questions before it starts. Two lines each are enough.

1. **Why?** What is the problem or the wish, and what exists already?
2. **What comes out?** The result, and what is left out.
3. **When is it done?** What I will look at to accept it.
4. **By when?** If the date is not known yet, this stays open.

**Table W-1.** Where the answers come from

| Kind of project | What it uses |
| --- | --- |
| Course or exam | The assignment sheet or the syllabus. Nothing more is written |
| Small work, easy to undo | One sentence in the chat. No folder and no registry row |
| Research, hardware, content, venture, personal | The four questions, in the state file |
| Software product, or anything public or costly | The long spec with eight questions, in section 1.1 |

### 1.1 The long spec

One page that says what and why, never how. For software, it is called a PRD (product requirements document).

| Section | Question |
| --- | --- |
| 1. Problem and users | Who has the problem, and what exists already: use, adapt or build? |
| 2. Goal | What is the one main thing it makes possible, or the claim to prove? |
| 3. Use cases | Who uses it, for what, and in which situation? |
| 4. Parts | What must exist now, and what can come later? Which examples are good, and why? |
| 5. Acceptance criteria | Which 3 to 5 checks or measured values show that it is done? |
| 6. Limits and risks | How much time is it worth, when does it end, and what could go wrong? |
| 7. Out of scope | What will it not do or cover? |
| 8. Open questions | What is not decided yet? |

## 2. Working on a project

```mermaid
flowchart LR
  A["1 Agree"] --> G1{{"Start it?"}} --> B["2 Make"] --> C["3 Check"] --> G2{{"Accept it?"}} --> D["4 Finish"]
```

**Figure W-1.** Steps that every project has. I decide at each six-sided box

1. **Agree:** the four questions of section 1.
2. **Make:** one part at a time, the riskiest first, on a copy or in the folder of the project.
3. **Check:** someone other than the maker compares the result with what was agreed.
4. **Finish:** it is submitted, presented, published or put into use. The final version and the lessons are saved.

The stages of one category, such as the stages of a thesis or the phases of a product, are in its rulebook.

## 3. Sessions and memory

### 3.1 A session

These steps hold with or without a skill. A skill for the start and one for the end of a session make them faster.

1. **Start:** read the row of the project in `projects_registry.md`, its rulebook and its `## Now` block.
2. **Work:** stay within what was agreed. A file that I edited is changed only from my latest copy.
3. **End:** update the `## Now` block and `## Open items` with its `Checked:` line, and add one log entry with the proof.
4. **Hand over:** if another agent goes on, the log entry says `From <Agent>:` with the state, the changed files and the next step. A line such as `For Claude:` marks what only one agent can do.

Each Friday all projects are reviewed, and once a month the notes are checked for errors.

### 3.2 What is saved where

**Table W-2.** One place for each kind of note

| What | Where | Name |
| --- | --- | --- |
| What is true now: status, next step, decisions, open questions | State file | `<prefix>_state.md` |
| What happened, and when | Log | `<prefix>_log.md` |
| A talk or a plan: what we said, compared or want to do | `discussions/` | `YYYY-MM-DD <topic>.md` |
| A knowledge page: what we know about a topic | `discussions/` | `<prefix>_<topic>.md` |
| A raw idea, one line each | `discussions/` | `<prefix>_ideas.md` |

1. **Every project can have one `discussions/` folder.** It is made with its first file.
2. **The level decides the folder.** A talk about several projects goes to the category folder, and a talk about My Digital Brain to `00 ai workflow/discussions/`. Private talks get their own folder, which no other project reads.
3. **Agents save a valuable talk without being asked,** when I can learn from it or will need it again, and say so.
4. **A talk keeps both voices.** My words are in quote blocks, and ideas of an agent are marked PROPOSED. A talk decides nothing by itself: a decision goes to the state file.
5. **A knowledge page is improved when something new is learned,** and names its sources.
6. **An index is made** when a folder has more than ten files: `<prefix>_discussions_index.md`.

## 4. How md files are edited

1. **The md file is the original.** I do not have to edit it: I comment in a chat, or in a copy that is easy to read, such as a Word file made from the md files. The approved change goes to the md file first. Then the copy is made again in the same session, without being asked, but never while it holds comments that were not handled.
2. **One editor per file.** Each agent and each app is a separate editor. Read the file again right before editing, and merge onto a newer copy, never over it.
3. **Header.** Rule files show `**Version X.Y**, YYYY-MM-DD (Last updated: YYYY-MM-DD HH:MM)`. Project files show `Last updated: YYYY-MM-DD HH:MM | Status: vX.Y (what changed)`, with only the last change. The time comes from the clock.
4. **Log entry:** `## [YYYY-MM-DD HH:MM] <session/ingest/file/lint/decision/weekly> | <title>`. Old entries are never rewritten.
5. **Status labels:** DECIDED (I said so), PROPOSED (not accepted yet), USED (I built on it without saying so), TBD. Agents never turn PROPOSED into DECIDED alone. Uncertain facts are marked `[VERIFY]`, and facts from general knowledge `[GEN]`.
6. **IDs:** D for decisions, L for lessons. They stand only in state files and logs, never in rule files. They belong to one project and are never reused.
7. **A new source** goes into the sources, the notation and the state file in one pass, as a summary in new words with a link. A contradiction gets a `CONFLICT:` line.
8. **A copy names its original.** A backup carries its date, and an exported file its version. Old versions go to `_old/` in the same folder and are never deleted.
9. **Paths** are relative inside md files. Full paths are only in the registry.
10. **Results and numbers stay in their project.** Other files only point to them.
11. **Size:** up to about 50 KB. Closed items then move to `<prefix>_archive.md`.
12. **Files that a program writes are never edited by hand.**

## 5. How a rule changes

A change can start at either end:

- **From the bottom up:** one project or category needs it. It is tried there first. The question “Upward” in Table W-3 asks whether it also helps elsewhere.
- **From the top down:** I decide something for every project. It is written at the top, and the question “Downward” finds every file that it reaches.

In both cases, a change that reaches several files is made in one full pass.

**Table W-3.** One full pass

| Step | What is done |
| --- | --- |
| 1. Collect | Comments and requests go into one list. A comment made during a pass joins it only if it changes the result |
| 2. Check | **Level:** which is the lowest level that fits?<br>**Upward:** would it help other projects too? Then it is proposed to me<br>**Downward:** which rulebooks, project files, skills and scripts does it reach?<br>**Overlap:** which text repeats it, contradicts it or becomes unnecessary? |
| 3. Write | One package holds the new text, the files that change or move, what could break and the way back |
| 4. Apply | First a dated copy, then all files, skills and GitHub, in one session |
| 5. Compare | The links open, and the scripts still run. One entry in the log names the decision |

1. **An agent finishes a pass alone when I asked for the change,** and reports once at the end. A change that an agent proposes waits for me.
2. **I always approve first:** a new purpose or priority, permanent deletion, spending, and anything public.
3. **There is one pass at a time.**
4. **Lists need no pass.** The registry, tool lists, state files and logs are updated during normal work.
5. **A new rule needs a reason:** the same mistake happened twice, or I ask for it.
6. **A public version holds only the structure and general rules,** never names of projects, people, employers or folders, or anything from `03_me.md`. I approve the exact text. A stranger can follow every sentence in it.

### 5.1 Template for a new rulebook

A rulebook holds only what is true for its category. A section without content is left out.

1. **Purpose:** one sentence on what the category is for.
2. **Roles and limits:** who does what, where it differs from the constitution.
3. **Rules:** only those that this category adds.
4. **Stages:** the steps of its projects, and when each one is finished.
5. **Done when:** what a result of this category usually has to show.
6. **Context and tools:** what an agent reads first, and what stays out.
7. **Repeated jobs:** each with its skill or its steps.
