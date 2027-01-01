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
| [`.agents/skills/skill_rules.md`](.agents/skills/skill_rules.md) | Rules that all skills (saved instructions for a repeated job) share |
| [`projects/00 ai workflow/ai_workflow_rules.md`](projects/00%20ai%20workflow/ai_workflow_rules.md) | One finished category rulebook as an example, with a glossary and the sources |
| [`CLAUDE.md`](CLAUDE.md), [`GEMINI.md`](GEMINI.md) | Only point to the files above, so that each agent finds them |

In all files, **“I” is you**, the owner. “Agents” are the AI agents that work for you.

## Quick start

1. Download this repo as a ZIP and open the folder with your AI agent. Keep your own version private, because `03_me.md` and the registry will describe your life.
2. Paste this:

   > Read `my-digital-brain/01_constitution.md` and `projects_registry.md`. Interview me, one question at a time, about my purpose, my current projects, how I like to work, and what you must never do. Then propose my own version of `03_me.md`, the registry and the purpose in the constitution. Mark everything that I did not say myself as PROPOSED. Change no file until I approve.

3. Correct what it proposes. Your version is the one that counts.
4. Start with one or two categories. Remove every rule that does not help you.

For an agent that reads `AGENTS.md`, such as Codex, save a copy of `GEMINI.md` under that name.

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
