# Intelli-Link

Claude, Codex, OpenCode and Antigravity in one Windows app. Give an agent a task and a folder, watch it work, steer it, and review every change before you keep it.

[Download 1.2.3 for Windows](https://github.com/A640k-glitch/intelli-link/releases/tag/v1.2.3) · [Website](https://intelli-link.pages.dev/) · [Documentation](https://intelli-link.pages.dev/docs/) · [Changelog](https://intelli-link.pages.dev/changelog/)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://intelli-link.pages.dev/images/task-light-2400.webp">
  <img alt="A Claude task with its task list and changes table, beside the Inspector with context use, activity and changed files" src="https://intelli-link.pages.dev/images/task-dark-2400.webp">
</picture>

You bring your own provider accounts or API keys. There is no Intelli-Link account, and the app's service runs on your PC. Each agent still sends its work to its own provider.

## What it does

### See what needs you

Chief of Staff is the home page. It lists what is waiting for an answer, then what failed, what is working and what finished today. You can write to it, or call it and talk, to inspect, steer, fork or start tasks.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://intelli-link.pages.dev/images/chief-light-2400.webp">
  <img alt="Chief of Staff with one task that needs an answer, one failed, two working and three finished today" src="https://intelli-link.pages.dev/images/chief-dark-2400.webp">
</picture>

### Decide what agents may do

Set Ask, Auto or Full once in Settings for every provider and chat, or pick a level for one new task. When an agent asks, you see the exact command before you allow it.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://intelli-link.pages.dev/images/approval-light-2400.webp">
  <img alt="Codex asks to run an npm install command, with the buttons Deny, Allow for session and Allow once" src="https://intelli-link.pages.dev/images/approval-dark-2400.webp">
</picture>

### Review the changes

The Inspector follows each step live. Its Diff tab shows every changed file, unified or split. The CLI and Preview tabs sit beside it, so you can run the project next to the chat.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://intelli-link.pages.dev/images/diff-light-2400.webp">
  <img alt="A task beside the Diff tab, with four changed files and the diff of store.js" src="https://intelli-link.pages.dev/images/diff-dark-2400.webp">
</picture>

### Run several agents at once

| | What it does |
| --- | --- |
| **Fork** | Carries a chat on in a new one, with any provider |
| **Swarm** | A lead agent splits a goal between 2 to 12 workers. You approve the plan first |
| **Race** | Gives 2 to 4 models the same task, so you can compare the results and merge one |
| **Schedule** | Runs a task daily or weekly while the app is open |

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://intelli-link.pages.dev/images/race-compare-light-2400.webp">
  <img alt="A finished race between three models, with their times, changed files and answers side by side" src="https://intelli-link.pages.dev/images/race-compare-dark-2400.webp">
</picture>

### Keep going when usage runs out

A chat that hits its limit shows when the limit resets and continues by itself afterwards. You can also fork it to another provider, or let the app do that for you.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://intelli-link.pages.dev/images/limit-light-2400.webp">
  <img alt="A chat with the notice that the Claude usage limit is reached, the reset time and a Fork now button" src="https://intelli-link.pages.dev/images/limit-dark-2400.webp">
</picture>

### Manage accounts in one place

Every provider is listed with the usage it has left. Add, switch or remove accounts under **Manage**.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://intelli-link.pages.dev/images/accounts-light-2400.webp">
  <img alt="Accounts and Failover settings with Claude, Codex, Antigravity and OpenCode and their weekly usage" src="https://intelli-link.pages.dev/images/accounts-dark-2400.webp">
</picture>

Also included: a command list for each provider (type `/`), pictures and files in chat, dictation, search over all tasks (`Ctrl+K`), and four themes: Graphite, Chalk, Ink and Kryptonite.

The screenshots show version 1.2.3 with sample data.

## Install

You need 64-bit Windows 10 or 11, about 2 GB of free space, and an account or API key for at least one provider. Git is needed for swarms, races and work in a separate copy.

1. Download `Intelli-Link-Setup-1.2.3.exe` (384 MB) from the [release page](https://github.com/A640k-glitch/intelli-link/releases/tag/v1.2.3).
2. Compare its SHA-256 checksum with the one on that page. The installer is not code-signed, so Windows SmartScreen may warn you.
3. Run it and connect a provider. Codex comes with the app. The app can install the programs of the other three.

The app does not update itself. To update, run the newer installer over the old one. The [install guide](https://intelli-link.pages.dev/docs/install/) has more detail.

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/A640k-glitch/intelli-link/issues). Say what you did, what you expected and what happened, and add the version and build from **Settings > About**.

Please don't post details of a security hole in a public issue. Open an issue that asks for a private contact instead.

This repository holds the Windows installers and release notes. The source code is not public.
