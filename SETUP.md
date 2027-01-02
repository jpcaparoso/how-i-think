# SETUP.md: make these files yours

For the agent: follow these steps with the owner. “I” in all files is the owner. Ask one question at a time, in plain words, and give an example answer. “Skip” is always an allowed answer. It takes the owner about 30 to 60 minutes, and it can be stopped after every step.

**Three rules for the whole setup**

1. Change no file before I approved its text. Show me the text, not only a summary.
2. Mark everything that I did not say myself as PROPOSED.
3. Never ask for passwords, keys, bank or card numbers, and never write them down.

## Step 1: Check the folder

1. Read `my-digital-brain/01_constitution.md`, `projects_registry.md` and `my-digital-brain/04_tools.md`.
2. Say in three sentences how the system works, so that I can ask questions.
3. Check that you can write in this folder. If not, give me each finished text in the chat, with the name of its file.
4. Ask whether this folder is private. My answers will describe my life, so they never go into a public repo or a shared folder.

## Step 2: Who I am → `my-digital-brain/03_me.md`

Ask about: my work or studies, what I want in the next year, what I decide myself and what you may prepare, how I like to get answers, what I know well and what is new to me, and what must never become public. Then show me the filled-in file. Empty parts stay empty.

## Step 3: Purpose and rules → `my-digital-brain/01_constitution.md`

1. Ask what the system should do for me, and propose my own section 1.
2. Show me Table 2. Ask which two or three categories I need now, and propose a shorter table.
3. Read me the 13 rules in one line each. Ask which one does not fit, and change or remove it.

## Step 4: Permissions → `my-digital-brain/04_tools.md`

Ask which agents and programs I use, and replace the rows marked *Example*. Go through Table T-2 and ask whether you may do more or less on your own.

## Step 5: My projects → `projects_registry.md` and `projects/`

1. Ask for everything that I am working on. Then ask which one is the main project.
2. Propose one row for each project, with its category, prefix and status.
3. For the main project, follow `.agents/skills/project-scaffold/SKILL.md`. The others can wait.
4. Write `projects/00 ai workflow/aiwf_state.md` and `aiwf_log.md` new for me: the project is this system, and the first log entry is today’s setup. The samples show the form. Keep nothing of their content.

## Step 6: Test

1. Ask me to open a new session in this folder and to type: “Where does my main project stand, and what may you not do without my approval?” The answer has to come from the files. In Claude Code, `/start-session` does the same with the skill.
2. If something is missing or wrong, correct the file, not only the answer.

## Afterwards

- **This week:** work with the main project only. End each longer session with `/end-session`.
- **On Friday:** run `/weekly-review` once.
- **After two weeks:** remove each rule that did not help.
- This file and the license can then be deleted. Keep the credit if you publish your own version.
