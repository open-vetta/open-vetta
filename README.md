<p align="center">
  <img src="docs/assets/banner.webp" alt="Open Vetta">
</p>

<h1 align="center">Open Vetta</h1>

<p align="center">
  An open-source desktop AI agent for real work — local-first, extensible, and under your control.
</p>

---

Open Vetta brings models, project files, local tools, and reusable capabilities into one desktop workspace. Use it for coding, documents, data, research, creative work, and repeatable workflows without giving up control of the environment where the work happens.

It is more than a chat interface: Vetta can inspect a workspace, use tools with visible permission boundaries, produce real files, and keep the execution trail available for review.

<p align="center">
  <img src="docs/assets/screenshot.png" alt="Open Vetta desktop workspace">
</p>

## Why Open Vetta

| | What it means |
|---|---|
| **Local-first workspace** | Projects, sessions, files, and execution live in the environment you choose. |
| **Bring your own models** | Connect supported providers, OpenAI-compatible endpoints, or local inference through BYOK. |
| **Real tools and artifacts** | Work with code, documents, spreadsheets, media, commands, and generated files in one task flow. |
| **Reviewable execution** | Tool calls, plans, permissions, progress, results, and recovery paths remain visible. |
| **Reusable workflows** | Extend the agent with skills, MCP servers, plugins, themes, knowledge, batch tasks, and automation. |
| **Open client stack** | The desktop app, CLI, SDK, plugin system, themes, mobile client, and IM gateway are developed in this repository. |

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [OpenVetta-x64.7z](../../releases) | Run installer → launch Open Vetta |
| **Linux x64** | [OpenVetta-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [OpenVetta-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## What you can do

- **Work in projects and sessions.** Keep task history, files, context, artifacts, and execution details together.
- **Use local and external tools.** Run commands, inspect files, connect MCP services, and approve sensitive operations explicitly.
- **Handle professional artifacts.** Preview and work with source code, PDF, Office files, spreadsheets, images, audio, video, SVG, and generated UI.
- **Scale a proven task.** Run the same workflow across directories with batch tasks, or schedule it as an automation.
- **Reuse organizational knowledge.** Build local knowledge bases and install reusable skills or scenarios.
- **Keep working away from the desk.** Use supported IM bridges, webhooks, notifications, quick entry, and native desktop integrations.

## Git and code review

Review what the agent changed, write the commit message, and commit without leaving the session.

<p align="center">
  <img src="docs/assets/git-graph.webp" alt="Git panel in Vetta with the conversation on the left, the commit graph in the middle, and a commit's files and diff on the right">
</p>

- **AI commit messages.** Click ✨ in the commit box and Vetta writes the message from your diff. It follows the rules in the project's `AGENTS.md` / `CLAUDE.md` first, then your own template, and matches the style of recent commits. Stop it at any time or edit the result, and pick the model it uses in settings. It never adds a session to your sidebar.
- **Review each turn.** See only the files changed in the last turn. Revert or restore them one by one, comment on specific lines, and send all your comments back to the agent at once.
- **Everyday Git in one panel.** Stage, discard, resolve conflicts, commit, amend, pull, and push. Switch branches and commit from the session's top bar too.
- **Commit graph.** Browse local and remote branches, and open any commit to see its files and diffs. Right-click to create a branch, check out, or reset; checkout and reset ask for confirmation first.

Staging only part of a file is not supported yet; use the built-in terminal for that.

### GitHub Workbench

The GitHub Workbench plugin lets you handle issues and pull requests without leaving Vetta. It is not preinstalled: open **Capabilities** in the sidebar, search for **GitHub Workbench**, and add it.

<p align="center">
  <img src="docs/assets/github-workbench.webp" width="49%" alt="GitHub Workbench page in Vetta with a list of items that need you and an open issue beside it">
  <img src="docs/assets/github-repository.webp" width="49%" alt="GitHub tab in a Vetta project showing repository stats, the current branch, and open issues">
</p>

- **See what needs you.** Review requests, your own pull requests with failing CI or requested changes, mentions, and assignments, all in one list.
- **Hand it to the AI.** Triage an issue, draft a reply, review a pull request, or fix CI in a new session inside your local clone. The AI is told to draft first and wait for your confirmation before it posts, merges, or pushes.
- **Keep the repository beside your code.** The GitHub tab shows repository stats, the current branch's pull request and checks, and every issue. It can also draft a pull request with AI.
- **Confirm before anything changes.** Commenting, approving, merging, labeling, and closing from the workbench show the exact command first.

It needs Vetta 0.6.32 or later and the [GitHub CLI](https://cli.github.com/), signed in with `gh auth login`.

## Remote development

Open a folder on an SSH host as a project. The agent's commands, file edits, and searches run on that machine, while model keys and session history stay on your computer.

<p align="center">
  <img src="docs/assets/remote-development.webp" alt="Remote project in Vetta with the conversation and a remote terminal on the left and the port mapping panel on the right">
</p>

- **Uses your existing SSH setup.** If `ssh host` works in your terminal, Vetta can connect. Import aliases from `~/.ssh/config`; jump hosts keep working.
- **Map remote ports to your computer.** The port mapping panel lists services running on the host with their process, command line, and start time. Map one with a click and preview it in the built-in browser, or stop the process holding a port.
- **A terminal on the host.** The session terminal opens in the remote project folder, and the Git panel works on the remote repository.
- **Background tasks keep running.** Dev servers the agent starts survive a dropped connection when Vetta's small helper can run on the host.

Remote hosts need Linux or macOS; you can connect from macOS, Windows, or Linux. Remote projects have no sandbox, so commands run with the permissions of your login account.

<p align="center">
  <img src="docs/assets/design-banner.webp" alt="Vetta Design">
</p>

## Vetta Design

Vetta Design is the design canvas built into the desktop app. Describe the screens you need, and Vetta lays them out side by side. Every frame is a real React page rather than a picture.

<p align="center">
  <img src="docs/assets/design-gallery.webp" width="49%" alt="Vetta Design gallery with ready-made styles">
  <img src="docs/assets/design-canvas.webp" width="49%" alt="Vetta Design canvas with the conversation on the left and a selected landing page frame on the right">
</p>

- **Design more than app screens.** Make mobile, watch, and desktop interfaces, landing pages, slides, and posters, and mix sizes in one design.
- **Point at what to change.** Select a frame or a single element and say what you want, or pin notes on the canvas for Vetta to work through.
- **Click through it.** Switch to interaction mode to follow real links between screens at preset device sizes.
- **Go back to any version.** Vetta saves a version after each change it completes, and restoring one keeps your current state too.
- **Take it with you.** Export images, PDF, or mockups, or send a `.vetdz` share file. The design itself is a `.vetd` folder of source files that can live in Git.

Open **Design** in the sidebar to start from a blank design or a ready-made style.

### Made with Vetta Design

These are release cards for Vetta itself, all designed in Vetta Design.

<p align="center">
  <img src="docs/assets/design-release-0.6.34.webp" width="49%" alt="Vetta 0.6.34 release card in a pixel game style">
  <img src="docs/assets/design-release-0.6.35.webp" width="49%" alt="Vetta 0.6.35 release card in a bold pop style">
  <img src="docs/assets/design-release-0.6.36.webp" width="49%" alt="Vetta 0.6.36 release card in a riso print style">
  <img src="docs/assets/design-release-0.6.39.webp" width="49%" alt="Vetta 0.6.39 release card in a neon sign style">
</p>

### Designs for every device

Vetta Design also covers multi-device work, with frames sized for each screen.

**Watch**

<p align="center">
  <img src="docs/assets/design-watch-sleep.webp" width="49%" alt="Sleep summary screen on a watch, designed in Vetta Design">
  <img src="docs/assets/design-watch-recorder.webp" width="49%" alt="Meeting recorder screen on a watch, designed in Vetta Design">
</p>

**iPad & iPhone**

<p align="center">
  <img src="docs/assets/design-ipad-meeting.webp" width="72%" alt="Meeting details on an iPad in Vetta Design interaction mode">
  <img src="docs/assets/design-iphone-community.webp" width="25%" alt="Community app home screen on an iPhone, designed in Vetta Design">
</p>

### Posters

These Vetta posters were designed in Vetta Design too.

<p align="center">
  <img src="docs/assets/design-poster-thanks-comic.webp" width="32%" alt="Thank-you poster for the LINUX DO community in a comic panel style">
  <img src="docs/assets/design-poster-thanks-handheld.webp" width="32%" alt="Thank-you poster for the LINUX DO community styled as a retro handheld console">
  <img src="docs/assets/design-poster-intro.webp" width="32%" alt="Open Vetta product poster with the app icon on a dark blue background">
</p>

### Logos

Vetta Design works for logos and app icons as well.

<p align="center">
  <img src="docs/assets/design-logo-play.webp" width="49%" alt="App icon with a white play symbol on a blue gradient shape, designed in Vetta Design">
  <img src="docs/assets/design-logo-hexagon.webp" width="49%" alt="App icon with a white letter G made of folded strips on a blue hexagon, designed in Vetta Design">
  <img src="docs/assets/design-logo-vetta-plans.webp" width="98%" alt="Eight app icon proposals for Open Vetta, designed in Vetta Design">
</p>

## Automation and batch tasks

Once a task works in a normal session, put it on a schedule or run it across many folders.

<p align="center">
  <img src="apps/docs-site/public/images/product/batch-tasks.webp" width="80%" alt="Batch Tasks in Vetta with 300 folders queued and three running at once">
</p>

**Automation: one task, on a schedule**

- **Pick when it runs.** Once, every few minutes, hourly, daily, weekly, monthly, or with a cron expression.
- **Start fresh or keep the context.** Each run can open a new session or continue in the same one.
- **Get the result where you chat.** Send it to a Claw conversation or a group bot webhook.
- **Check what happened.** The run history shows successes, failures, and skipped or missed runs, and opens the session behind each run.

**Batch tasks: one prompt, many folders**

- **Every folder gets its own session.** Set the prompt, model, and timeout once, and choose how many run at the same time.
- **Check for real files.** List the files each folder must end up with; a task only counts as done when they exist.
- **Rerun only the failures.** Reset the failed folders without touching the finished ones.

Automations run on your computer, so Vetta must be open and the computer awake. Missed runs are recorded but not made up later.

## Plugins

Plugins add new pages, panels, and agent tools to Vetta. Find them under **Capabilities** in the sidebar, next to skills, MCP connectors, and bundles.

<p align="center">
  <img src="docs/assets/abilities.webp" width="49%" alt="Abilities page in Vetta listing plugins, skills, and connectors to add">
  <img src="docs/assets/plugin-detail.webp" width="49%" alt="Detail page of the Memory plugin with buttons to disable, reload, review permissions, and remove it">
</p>

- **Change more than the chat.** A plugin can add a full page, an activity or bottom panel, file previews, message cards, and top bar buttons.
- **Give the agent new abilities.** Plugins can register tools and hooks, and bundle skills, MCP servers, agents, and teams. They can also connect model, image, video, and OCR services.
- **You approve the permissions.** Each plugin declares what it needs. You grant permissions when you enable it and can review them later.
- **Use your own sources.** Add a GitHub repository as an ability source, including private ones, or import a `.vettapkg` file.

Git, Vetta Design, and the built-in browser are plugins too. To write your own, see [Build a plugin from any directory](#build-a-plugin-from-any-directory).

## Extension model

Vetta exposes several extension levels so a simple workflow does not need to become a full plugin:

| Extension | Use it for |
|---|---|
| **Skill** | Teach the agent a repeatable method or domain workflow. |
| **MCP** | Connect external tools and data over a standard protocol. |
| **Plugin** | Extend the desktop UI, files, messages, tools, and host actions. |
| **Theme** | Replace the visual system and provide theme-specific pages. |
| **SDK / RPC / CLI** | Embed or drive the agent from another application or process. |

### Build a plugin from any directory

You do not need this repository, or a Vetta source checkout, to build a plugin. Nor does an agent:

```bash
npx @vetta-org/plugin-cli init --id my-plugin --name "My Plugin"
cd my-plugin && npm install
npx vetta-plugin-cli docs        # where the manual is, and which SDK version it documents
npm run install:vetta            # build, package, install into the running desktop app
npx vetta-plugin-cli watch       # hot reload: the host loads the plugin from this directory
```

`init` also writes an `AGENTS.md`, so **any** coding agent — Claude Code, Cursor, or Vetta's own —
picks the project up without host-side setup. The plugin manual ships inside
`@vetta-org/plugin-sdk`, so the contract an agent reads is the contract the project compiles
against; `docs` locates it rather than anyone hard-coding a `node_modules` path.

To publish several abilities from one repository, scaffold a marketplace:

```bash
npx @vetta-org/plugin-cli init hub --name my-market \
  --repository https://github.com/me/my-market --min-app-version 0.55.0
```

That lays down the index, the `abilities/` layout, a repository-level `AGENTS.md`, and CI running
`vetta-plugin-cli sync --check`, which keeps `.vetta/marketplace.json` reconciled with each ability
package. Development commands always act on the nearest ability directory, so working inside a
marketplace is identical to working on a standalone plugin.

Plugins declare capabilities in `plugin.json`; privileged operations are authorized by the host and checked again at runtime. Plugins run inside the desktop renderer and should be treated as curated code, not as an arbitrary-code sandbox.

## Data and build modes

A source checkout produces the **lite** build by default. It has no dependency on a Vetta-operated backend: no account, subscription, remote administration, or hosted marketplace is required. Model requests go to the endpoint you configure, and credentials remain in local credential storage.

Official installers may enable the optional Vetta Serv integration for accounts, subscriptions, and a hosted marketplace. That integration is selected at build time; it is not silently enabled in a lite build.

Local-first does not mean zero network traffic. Model providers, MCP servers, plugins, webhooks, IM integrations, and update sources can each create their own data boundary. ## License

Licensed under Apache-2.0.
