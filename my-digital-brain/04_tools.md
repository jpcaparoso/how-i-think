# tools.md: agents, tools and permissions

**Version 3.1**. “I” is the owner. Everything that works in My Digital Brain, and what it may do. A tool that is not in this list is not used, and the list changes in the same session as the tool. Passwords and keys never enter this file. The rows marked *example* are to be replaced.

## 1. Agents

Every agent works as a peer under me. `CLAUDE.md`, `GEMINI.md` and `AGENTS.md` only point to the files, so a note for one agent is written here.

**Table T-1.** Agents

| Agent | Used for | Cannot do |
| --- | --- | --- |
| *Example:* Claude Code | md files, code, skills, reviews | |
| *Example:* Gemini | md files, second research and reviews | |
| *Example:* a chat app without access to the folder | Ideas, drafts, second opinions | It never gets private material |

**An agent’s own memory** is usually a folder on one computer or an account that no other agent can read. Lasting facts go into these files: about me into `03_me.md`, about a project into its state file.

## 2. Permissions

**Table T-2.** What every agent may do

| Area | Acts alone, then reports | Needs my approval first | Never |
| --- | --- | --- | --- |
| Decisions | Recommend one option, with the reason | Start, park or close a project | Record a proposal as DECIDED |
| Notes | Update state files and add log entries, after reading the newest version | A new rule that I did not ask for | Rewrite a log or overwrite a newer version |
| Folders | Create files inside a project’s own folder. Move or rename files in a full pass that I asked for | Any other move, and permanent deletion | Delete old versions; they go to `_old`. Old versions of code stay in version control |
| Code | Write and test in a sandbox (on a copy), open a pull request | Merge it and install it; one approval covers both | Put an untested change into daily use |
| Tools | Search, compare and recommend | Install a tool or give it new access | Write passwords or keys in notes or chat |
| Papers and slides | Draft text and suggest changes | Make a new version, submit a file | Invent a source, a number or a result |
| Messages and posts | Write a draft | Send, publish or share | Reveal private material |
| Money | Compare prices and calculate | Any purchase or order | Store bank or card numbers |

An agent can miss a written rule. A limit that must never be broken becomes a hook, a script that runs every time.

## 3. Skills

The originals are in `.agents/skills/<skill>/SKILL.md`, and their shared rules in `.agents/skills/skill_rules.md`.

**A skill can start from its slash command or from what I ask for.** An agent starts a skill by itself only if it reads or drafts. A skill that changes many files is offered in one line and starts after my yes.

These five come with the files. Start with the first two, and add the others when you need them:

| Skill | Job | Starts |
| --- | --- | --- |
| `/start-session` | Load the status, deadlines, open items and next step of one project | By itself |
| `/end-session` | Record what changed, what was decided and the proof | Asks me first |
| `/project-scaffold` | Ask the questions, then set up a new project | Asks me first |
| `/weekly-review` | Review every project | On its schedule, or asks me first |
| `/monthly-health-check` | Check the notes for errors. It only reports | On its schedule, or asks me first |

An agent without slash commands gets the same in words: “Follow `.agents/skills/start-session/SKILL.md` for my course paper.”

## 4. Helpers (subagents)

| Helper | Job | State |
| --- | --- | --- |
| *Example:* code reviewer | Reads one finished change with fresh eyes and reports at most five findings. It changes nothing | |

## 5. Connections, programs and scheduled tasks

| Name | Job or reach | Runs when, and where |
| --- | --- | --- |
| *Example:* calendar connector | Reads dates | When asked |
| *Example:* backup script | Makes a dated copy of the notes | Every night, home computer |

## 6. How a tool is added or removed

**Table T-3.** Life of a tool

| Stage | What happens | Who decides |
| --- | --- | --- |
| Candidate | It waits in a list, not installed, until a project needs it | Either |
| Check | Its maker, last update, cost and requested permissions are checked | Either |
| Trial | It does one real job in a sandbox (on a copy) | Me, if something must be installed |
| In use | It gets an entry in this file | Me |
| Review | It is marked keep, fix or remove once a month | An agent proposes, I decide |
| Removed | It is uninstalled, its access is withdrawn and the reason is noted | Me |

1. **One job has one tool.** A new tool replaces the old one.
2. **Least privilege applies to every tool.** It gets only the access that its job needs.
3. **A tool unused for three months is marked for removal.**
4. **A job done by hand three times becomes a candidate for a skill.**
5. **A changed skill passes an eval (repeated test)** before it replaces the old version.
