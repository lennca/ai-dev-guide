---
title: Context and instructions
---

An agent only works with what is in its **context**: your prompt, the files it reads and the output of the commands it runs. A new session starts without your earlier conversations, so anything you explained last time is gone, kind of. Some tools [[#Memory across sessions and agents|remember things]].

To avoid repeating yourself, write the important things down in an `AGENTS.md` file. Think of it as a README for agents: `README.md` is for people, and `AGENTS.md` holds what an agent needs.[^agents] Keep it short and accurate, because the agent follows a focused file more reliably.[^memory]

This page covers how to:

- [[#Where to put it|Choose where to put your agent instructions]]
- [[#What to write|Decide what to write in them]]
- [[#Memory across sessions and agents|Share memory between sessions and agents]]
- [[#When instructions aren't enough|Handle what instructions can't do]]

## Where to put it

| Level | Location | Use it for |
| --- | --- | --- |
| Personal | Your agent's settings folder (see its documentation) | Your preferences in all projects |
| Project | The repository root | Rules for everyone working on the project |
| Folder | A subfolder | Rules for only that part |

```text
my-project/
├── AGENTS.md          # the whole project
├── frontend/
│   └── AGENTS.md      # only the frontend
└── backend/
    └── AGENTS.md      # only the backend
```

Files in subfolders add more specific instructions for that part of the project. Tools combine them in different ways, so avoid rules that contradict each other.[^agents][^memory]

## What to write

**There are no required fields; it's ordinary Markdown.** Common sections are a *project overview*, *build and test commands*, *code style*, *testing* and *security*. Include what you would tell a new teammate.[^agents]

The table below follows Claude Code's best practices.[^best]

| Include                                         | Leave out                           |
| ----------------------------------------------- | ----------------------------------- |
| How to check the work, such as the test command | What the agent can read in the code |
| Decisions the code doesn't show                 | The folder structure                |
| Traps, such as a folder that must not be edited | Long procedures                     |
| Things you have had to correct twice            | Vague advice like "write good code" |

Be concrete and keep it short. Claude Code's documentation recommends **fewer than 200 lines** per file.[^memory]

**Example**

```markdown
# Sample AGENTS.md file

## Dev environment tips
- Use `pnpm dlx turbo run where <project_name>` to jump to a package instead of scanning with `ls`.
- Run `pnpm install --filter <project_name>` to add the package to your workspace so Vite, ESLint, and TypeScript can see it.
- Use `pnpm create vite@latest <project_name> -- --template react-ts` to spin up a new React + Vite package with TypeScript checks ready.
- Check the name field inside each package's package.json to confirm the right name—skip the top-level one.

## Testing instructions
- Find the CI plan in the .github/workflows folder.
- Run `pnpm turbo run test --filter <project_name>` to run every check defined for that package.
- From the package root you can just call `pnpm test`. The commit should pass all tests before you merge.
- To focus on one step, add the Vitest pattern: `pnpm vitest run -t "<test name>"`.
- Fix any test or type errors until the whole suite is green.
- After moving files or changing imports, run `pnpm lint --filter <project_name>` to be sure ESLint and TypeScript rules still pass.
- Add or update tests for the code you change, even if nobody asked.

## PR instructions
- Title format: [<project_name>] <Title>
- Always run `pnpm lint` and `pnpm test` before committing.
```

For a real example, see the [`AGENTS.md`](https://github.com/lennca/ai-dev-guide/blob/main/AGENTS.md) used in this site's repository.

## Memory across sessions and agents

Some tools save their own notes between sessions. Claude Code calls this **auto memory**, and keeps the notes on your computer.[^memory]

To share knowledge with other people and agents:

- **Shared memory:** files in the repository, such as `AGENTS.md`.
- **External memory:** a separate tool that agents connect to, for example through [[mcp|MCP]].

## When instructions aren't enough

- **Must never happen?** Add a guardrail that is enforced, since an agent may not follow instructions.[^memory] For example, a [[git-and-github|GitHub ruleset]] protects `main`, a [[sandbox|sandbox]] limits what the agent can reach, and [hooks](https://code.claude.com/docs/en/hooks-guide) can block actions.[^hooks]
- **A procedure you repeat now and then,** such as making a release? Write it as an [[agent-skills|agent skill]]: the agent loads the full steps only when the task needs them.[^best]
- **Should the agent remember corrections?** Use its memory, such as `/memory` in Claude Code.[^memory]

## Sources and further reading

[^memory]: [How Claude remembers your project](https://code.claude.com/docs/en/memory), Claude Code documentation
[^agents]: [AGENTS.md](https://agents.md/), the website for the format
[^best]: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices), Claude Code documentation
[^hooks]: [Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide), Claude Code documentation
