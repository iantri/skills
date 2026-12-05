# Ian's Agent Skills

Reusable skills for AI agents.

## Skills

- [Writing with plain language](writing-with-plain-language/SKILL.md) — guidance for clear, audience-focused writing.

## Install

### With the Skills CLI

From your project directory, run this command with the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add iantri/skills --skill writing-with-plain-language
```

The CLI installs the skill for the current project by default. Add `-g` to make it available across projects. To see what the repository offers without installing anything, run:

```sh
npx skills add iantri/skills --list
```

### Manually

Download or clone this repository, then copy the entire `writing-with-plain-language/` folder into the skills directory your coding agent uses. Many agents load skills from `~/.agents/skills/`. Claude Code uses `~/.claude/skills/` for personal skills. Check your agent’s documentation for the right folder.

For example, if your agent uses `~/.agents/skills/`, run these commands from the repository root:

```sh
mkdir -p ~/.agents/skills
cp -R writing-with-plain-language ~/.agents/skills/
```

To install the skill for just one project, copy the folder into that project's skills directory instead, such as `.agents/skills/` or, for Claude Code, `.claude/skills/`.
