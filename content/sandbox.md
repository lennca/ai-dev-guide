---
title: Sandboxing agents
---

Running coding agents safely with Docker Sandboxes (`sbx`).

A coding agent runs commands on your behalf. [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (`sbx`) runs the agent in its own isolated environment, so it doesn't get free access to the rest of your computer.

> [!note] Last checked
> 2026-12-30, against Docker's documentation. These tools change often.

## Install

On macOS (Sonoma 14 or later, Apple silicon):

```bash
brew trust docker/tap
brew install docker/tap/sbx
```

For Windows and Ubuntu, see the [install guide](https://docs.docker.com/sandboxes-cli/install/).

Then sign in with your Docker account:

```bash
sbx login
```

## Start your first agent

Go to your project folder and start Claude Code in a sandbox:

```bash
cd my-project
sbx run --name my-sandbox claude
```

The first run takes longer because the image has to download. With a Claude subscription, type `/login` inside Claude Code. With an API key, run `sbx secret set anthropic` before starting.

By default the agent works directly on your project folder, so its changes appear on your computer immediately. To give it a separate Git clone, add `--clone`:

```bash
sbx run --clone --name my-sandbox claude .
```

## Everyday commands

| Task | Command |
| --- | --- |
| List sandboxes | `sbx ls` |
| Resume a sandbox | `sbx run --name my-sandbox` |
| Stop, keeping files | `sbx stop my-sandbox` |
| Remove | `sbx rm my-sandbox` |

Removing a sandbox deletes what was installed inside it. In clone mode, fetch or push your commits first.

## Network access

Outbound traffic is controlled by a policy. If the agent can't reach a site, check what was blocked and allow only what you need:

```bash
sbx policy log my-sandbox
sbx policy allow network --sandbox my-sandbox example.com
```

## Open a web app running in the sandbox

```bash
sbx port publish my-sandbox 8080:8080
```

The app must listen on `0.0.0.0`, not only `127.0.0.1`.

## GitHub access

To let the agent push to GitHub without putting a token inside the sandbox:

```bash
sbx secret set github --sandbox my-sandbox -t "$(gh auth token)"
```

This lets the agent act with your GitHub permissions, so consider a token limited to the repositories it needs.
