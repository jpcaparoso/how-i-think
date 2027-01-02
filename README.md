# My Digital Brain

**A small set of Markdown files that tells your AI agents how you think, what you are working on, and what they may do.**

Prompts tell an AI what to do once. These files tell it every time: what matters, who decides, where everything is, and when work counts as done.

There is nothing to install. It works with Claude Code, Gemini, and any other agent that can read files in a folder.

## Files

| File | What it holds |
| --- | --- |
| [`my-digital-brain/01_constitution.md`](my-digital-brain/01_constitution.md) | Purpose, structure and core rules |
| [`my-digital-brain/02_workflow.md`](my-digital-brain/02_workflow.md) | How a project starts, runs and ends, where notes go, and how a rule changes |
| [`my-digital-brain/03_me.md`](my-digital-brain/03_me.md) | Who you are and how to work with you. A form to fill in, and private |
| [`my-digital-brain/04_tools.md`](my-digital-brain/04_tools.md) | Agents, tools and permissions |
| [`projects_registry.md`](projects_registry.md) | The map: where everything is, with one row for each project |
| [`.agents/skills/`](.agents/skills/) | Five skills (saved instructions for a repeated job), and [`skill_rules.md`](.agents/skills/skill_rules.md) with the rules that they share |
| [`.claude/skills/`](.claude/skills/) | Pointers to the same skills, because Claude Code looks there |
| [`projects/00 ai workflow/ai_workflow_rules.md`](projects/00%20ai%20workflow/ai_workflow_rules.md) | One finished category rulebook as an example, with a glossary and the sources |
| [`aiwf_state.md`](projects/00%20ai%20workflow/aiwf_state.md), [`aiwf_log.md`](projects/00%20ai%20workflow/aiwf_log.md) | A sample project, filled in: what is true now, and what happened |
| [`SETUP.md`](SETUP.md) | The steps that turn these files into yours. Your agent follows them |
| [`CLAUDE.md`](CLAUDE.md), [`GEMINI.md`](GEMINI.md), [`AGENTS.md`](AGENTS.md) | Only point to the files above, so that each agent finds them |

In all files, **“I” is you**, the owner. “Agents” are the AI agents that work for you.

## Quick start

**You need** an AI agent that can read and write files in a folder, such as Claude Code, Gemini CLI or Codex, and 30 to 60 minutes.

1. **Get the files.** On GitHub, choose **Code**, then **Download ZIP**, and unpack it. Keep your version private, because `03_me.md` and the registry will describe your life. A fork of a public repo is public, so use the ZIP or a new private repo.
2. **Open the folder** with your agent. The top folder is the one with this README.
3. **Paste this:**

   > Set up My Digital Brain for me. First read `SETUP.md`, `my-digital-brain/01_constitution.md` and `projects_registry.md`. Then follow `SETUP.md` step by step. Interview me, one question at a time, about who I am, my purpose, my current projects, how I like to work, and what you must never do. Propose my own version of `03_me.md`, the purpose and categories in the constitution, the permissions, the registry, and the state file and log of my first project. Replace every example and every sample. Mark everything that I did not say myself as PROPOSED. Change no file until I approve its text. At the end, give me a question that tests in a new session whether it works.

4. **Correct what it proposes.** Your version is the one that counts. You can stop after any step and go on later with: “Go on with `SETUP.md`. Check first what is done already.”

## Every day

| When | In Claude Code | In any other agent |
| --- | --- | --- |
| You start to work | `/start-session` | “Follow `.agents/skills/start-session/SKILL.md` for my course paper” |
| You stop | `/end-session` | The same with `end-session` |
| You have a new project | `/project-scaffold` | The same with `project-scaffold` |
| Once a week | `/weekly-review` | The same with `weekly-review` |
| Once a month | `/monthly-health-check` | The same with `monthly-health-check` |

Start with one or two categories and the first two skills. Remove every rule that does not help you.

**If something does not work**

- **The agent knows nothing about you:** it was opened in another folder. Open the top folder, or say: “Read `CLAUDE.md` and follow it.”
- **Claude Code does not show the skills:** check that the folder `.claude` is there, because some computers hide names that start with a dot. Then start Claude Code again.
- **It forgets what you decided:** the decision was only in the chat. End the session with `/end-session`.

## What is different here

- **The work is shared, and the decisions are not.** An agent can research, draft, build and test. Only you decide what matters and what is finished.
- **The maker is never the only one who checks.**
- **Every fact lives in one place.** Everything else points to it.
- **Labels stop an AI from turning its suggestions into your decisions:** DECIDED, PROPOSED, USED, TBD.
- **Rules move both ways.** What works in one project can move up, and what you decide for everything moves down, in one full pass.

## Where it comes from

It started as the private rulebook of one person and was rewritten for general use. It builds on [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy for the memory, and on [icm-architect](https://github.com/RinDig/icm-architect) by Jake Van Clief for the folders. All sources are at the end of the [AI Workflow rulebook](projects/00%20ai%20workflow/ai_workflow_rules.md#7-sources).

Earlier versions were one file called `how-i-think.md`. It is still in the history of this repo.

## Contributing

Open an issue with the rule that you would change and the mistake that taught you so.

## License

[MIT](LICENSE)
