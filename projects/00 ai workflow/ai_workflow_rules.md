# AI Workflow

**Version 3.0**. “I” is the owner. `my-digital-brain/01_constitution.md` comes first. This rulebook adds only what is specific to AI Workflow. It is also an example for the rulebooks of other categories.

AI Workflow serves every other category. It keeps the agentic harness (My Digital Brain) useful and simple.

## 1. Contents

1. Contents
2. Roles and limits
3. Reviews
4. Rules for improvements
5. Context and SOPs
6. Glossary
7. Sources

## 2. Roles and limits

**Table AI-1.** Functions in AI Workflow

| Function | Who does it | Limit |
| --- | --- | --- |
| Propose an improvement | Either | The same problem has appeared twice |
| Build a skill, hook, script or scheduled task | Either | One change at a time, in a sandbox (on a copy) |
| Verify it (test) | Either, but not the maker alone | One project first, then the rest |
| Accept a tool, a rule or a new structure | Me | Nothing is installed before a project needs it |
| Remove a tool or a rule | Me | The agent lists what is unused and why |

## 3. Reviews

An agent keeps nothing from its context window when a session ends. The state files, logs and registry keep it, and the reviews keep them true. Each review can be a skill.

**Table AI-2.** Reviews

| Review | When | Checks | Updates |
| --- | --- | --- | --- |
| `/start-session` | Start of work | Status, deadlines, open items and the current step of one project | Nothing |
| `/end-session` | End of a long session. A short piece of work ends with the short handoff in `my-digital-brain/02_workflow.md`, section 3.1 | What changed, what was decided and the proof | State file and log, as the handoff to the next session |
| `/weekly-review` | Once a week | Every project and passed deadlines | Registry and state files |
| `/monthly-health-check` | Once a month | Errors in the notes, skipped rules and unused tools | A report with proposals, and one line in the log. It changes nothing else |

## 4. Rules for improvements

1. **Only one agent edits a file at a time.**
2. **A change runs on one project** before it applies to the rest.
3. **An improvement is done** when it has run for one week without a fix.
4. **Code lives in version control, and notes and rules live in this folder.** Passwords and keys go in neither.
5. **The steps of a repeated job belong in a skill,** not in the rule files.

## 5. Context and SOPs

**Table AI-3.** Context engineering for AI Workflow

| Part | Content |
| --- | --- |
| Read first | `projects_registry.md`, `my-digital-brain/04_tools.md` and `.agents/skills/skill_rules.md` |
| Tools | The agent, the folder with the notes, and version control |
| Kept out | Large libraries of saved links. A short list of useful tools is read instead |

**Table AI-4.** SOPs

| Job | SOP |
| --- | --- |
| Start and finish a work session | `/start-session`, `/end-session` |
| Review all projects | `/weekly-review`, `/monthly-health-check` |
| Set up a new project | `/project-scaffold` |
| Add a source or keep an answer | `my-digital-brain/02_workflow.md`, sections 3.2 and 4 |
| Add, check or remove a tool | `my-digital-brain/04_tools.md`, section 6 |
| Change a rule or the structure | `my-digital-brain/02_workflow.md`, section 5 |

## 6. Glossary

**Table AI-5.** Standard terms in plain words

| Standard term | Plain word | Meaning |
| --- | --- | --- |
| Model | Engine | The AI that reads, thinks and writes, such as Claude or Gemini |
| Agent | AI at work | A model that uses tools in a loop until the job is done |
| Agentic harness | My Digital Brain | Everything around the model: instructions, memory, tools, permissions and checks |
| Instructions (CLAUDE.md, GEMINI.md) | Constitution, rule files | What the agent reads at the start of its work |
| Context window | Desk space | All the agent can hold in mind at one time |
| Context engineering | Choosing what the agent reads | Giving the agent just enough of the right information |
| Persistent memory | Notes, registry, logs | What is kept after a session ends |
| Single source of truth | Each fact written once | One original, and the rest point to it |
| Interface | The page I comment on | Where I read, comment and decide. The md files receive the approved text |
| Handoff | `/end-session` | Passing the state of the work to the next session or agent |
| Tool registry | Tool list | The list of everything an agent can use |
| Skill | SOP for the agent | Saved instructions for a repeated job, started with a slash command or by what I ask for |
| Subagent | Helper | A separate agent that does one job in its own context window and reports back |
| Connector, MCP server | Connection | A link to another app |
| CLI tool | Command tool | A program run by a typed command |
| Hook | Automatic block | A script that always runs at a fixed moment, to stop a forbidden action or record a change |
| Scheduled task | Scheduled job | Work that starts by itself |
| Permissions, least privilege | Limits on the agent | What an agent may do, kept to the minimum |
| Guardrail | Must never happen | A limit that stops harm, by a rule, a hook or a review |
| Human-in-the-loop | I approve | A person decides at the key points |
| Approval gate | Start it? Accept it? | A point where work stops until I decide |
| Intake | Catch | Collecting ideas before any work starts |
| Spec, PRD (product requirements document) | One-page brief | What to build, for whom, and what is left out |
| Acceptance criteria | What done looks like | The checks that decide whether the work passes |
| Verification | Check | Proof that the work meets the criteria, by someone other than its maker |
| Eval | Repeated test | The same test run again to compare versions of a skill or an agent |
| Sandbox | A copy | A safe place where mistakes cannot damage the original |
| Rollback | Way back | Returning to the last version that worked |
| Audit log | Log | A record of what was changed and when |

## 7. Sources

The ideas come from these public sources. My own experience decides what stays.

**Table AI-6.** Sources and what was used

| Source | What was used |
| --- | --- |
| [LLM Wiki, Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Three layers: untouched sources, notes that the AI keeps up to date, and one file of rules |
| [second-brain-skill, ChavesLiu](https://github.com/ChavesLiu/second-brain-skill) | Originals are never modified, and a health check looks for errors |
| [COG second brain, huytieu](https://github.com/huytieu/COG-second-brain) | One set of rules serves Claude, Gemini and other tools through CLAUDE.md, GEMINI.md and `.agents` |
| [obsidian-second-brain, eugeniughelbur](https://github.com/eugeniughelbur/obsidian-second-brain) | Health checks only report, and logs are only added to |
| [How Claude remembers a project, Anthropic](https://code.claude.com/docs/en/memory.md) | A rule is added when a mistake happens a second time, and a firm limit needs a hook |
| [Claude Code best practices, Anthropic](https://code.claude.com/docs/en/best-practices.md) | Give Claude a check that passes or fails, and let it ask the questions for the spec |
| [icm-architect, Jake Van Clief](https://github.com/RinDig/icm-architect) | Each fact has one home, and folders with short text files show an agent its way |
| [Shape Up, Basecamp](https://basecamp.com/shapeup/1.5-chapter-06) | A brief names the problem, the time it is worth, the solution, the traps and what is left out |
| [Guidance for preparing SOPs, US EPA](https://www.epa.gov/sites/default/files/2015-06/documents/g6-final.pdf) | Keep it concise, have someone else test it, review it regularly |
| [Spec Kit, GitHub](https://github.github.com/spec-kit/) | Specify, plan, then build, with a written page for each phase |
| [Vibe-coding workflow, KhazP](https://raw.githubusercontent.com/KhazP/vibe-coding-prompt-template/main/README.md) | Research first, then the smallest useful feature and how to check it |
| [AI workflow for solo builders, Atomic Object](https://spin.atomicobject.com/ai-powered-solo-developer/) | Human time goes to defining and prioritizing the work |
| [Claude Code glossary, Anthropic](https://code.claude.com/docs/en/glossary.md) | Meaning of agentic harness, context window, skill, subagent, hook, connector and scheduled task |
| [Agent glossary, Hugging Face](https://huggingface.co/blog/agent-glossary) | Meaning of harness, context engineering and memory |
| [Agentic engineering glossary, Mainmatter](https://mainmatter.com/blog/2026/08/25/agentic-engineering-glossary/) | Meaning of handoff, eval and sandbox |
| [Agentic engineering, Addy Osmani](https://addyosmani.com/agentic-engineering/) | Meaning of guardrail, human-in-the-loop, spec and acceptance criteria |
