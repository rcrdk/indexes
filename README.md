# 📇 Indexes

Personal catalog of tools, configs, and workflows I use day to day. Each entry links upstream — this repo is the map, not the source.

---

## 🤖 AI Tools

**[agent-kit](https://github.com/rcrdk/agent-kit)** is my ready-to-copy `.claude/` folder for Claude Code, made for TypeScript and React projects. Each project keeps its own copy of the files: no submodules, symlinks, or build step.

| Resource | Description |
| -------- | ----------- |
| [Quick start](https://github.com/rcrdk/agent-kit#quick-start) | Install the kit in a project from a local clone |
| [Which skill?](https://github.com/rcrdk/agent-kit#which-skill) | Where to start for each kind of task |
| [Skills](https://github.com/rcrdk/agent-kit#skills) | `/rcrdk-*` steps to plan, build, test, review, and ship |
| [Rules](https://github.com/rcrdk/agent-kit#rules) | Standards for code, tests, docs, and security, loaded with matching files |
| [Agents](https://github.com/rcrdk/agent-kit#agents) | Independent code and security reviews |
| [Hook and permissions](https://github.com/rcrdk/agent-kit#hook-and-permissions) | Ask before risky Git commands, and block `.env` files |
| [MCP servers](https://github.com/rcrdk/agent-kit#mcp-servers) | Optional code graph search and browser control |
| [Foundations](https://github.com/rcrdk/agent-kit/blob/main/docs/foundations.md) | How the parts fit together |
| [Flows and adoption](https://github.com/rcrdk/agent-kit/blob/main/docs/flows-and-adoption.md) | Strict and Lean workflows, and how to adopt the kit |

The full list of skills and rules stays in the agent-kit README, so it is not repeated here. Send reusable changes to agent-kit, then [update each project](https://github.com/rcrdk/agent-kit#updating) with `/rcrdk-update-agent-kit`.

---

## 🧰 Utilities

Day-to-day helpers from [rcrdk/utils](https://github.com/rcrdk/utils) — TS/React utilities, scripts, and DX tooling. Its `.claude/` folder comes from [agent-kit](https://github.com/rcrdk/agent-kit).

| Guide | Description |
| ----- | ----------- |
| [Overview](https://github.com/rcrdk/utils/blob/main/README.md) | Next.js 16 shell, scripts, structure, conventions |
| [Util functions](https://github.com/rcrdk/utils/blob/main/src/utils/README.md) | Pure helpers by domain — `groupBy`, `generateSlug`, `cn`, authenticated server action wrappers |
| [Components](https://github.com/rcrdk/utils/blob/main/src/components/README.md) | Shared React components — conventions, index, and usage (e.g. polymorphic `PolymorphicComponent` with an `as` prop) |
| [Hooks](https://github.com/rcrdk/utils/blob/main/src/hooks/README.md) | Shared React hooks — debounce, storage, observers, geolocation, IndexedDB, and more |
| [Lib](https://github.com/rcrdk/utils/blob/main/src/lib/README.md) | Third-party integrations — Auth.js, Sentry, and TanStack Query wrappers |
| [Auth](https://github.com/rcrdk/utils/blob/main/src/lib/auth/README.md) | Google OAuth setup, session helpers, and protected action integration |
| [Sentry](https://github.com/rcrdk/utils/blob/main/src/lib/sentry/README.md) | Error reporting and Sentry SDK configuration |
| [Config](https://github.com/rcrdk/utils/blob/main/src/config/README.md) | Shared constants — auth route paths, IndexedDB stores, TanStack Query defaults |
| [Developer experience](https://github.com/rcrdk/utils/blob/main/README-DX.md) | ESLint, Prettier, Husky, commitlint, TypeScript |
| [Agent setup](https://github.com/rcrdk/utils/blob/main/README-AGENTS.md) | How the agent-kit files are set up in utils |
| [Agent guide](https://github.com/rcrdk/utils/blob/main/CLAUDE.md) | Conventions, commands, Next.js docs index |
| [Editor setup](https://github.com/rcrdk/utils/blob/main/.vscode/README.md) | VS Code / Cursor — extensions, aliases, Tailwind IntelliSense |

---

## ⚙️ Workflows

Shell aliases, Git SSH setup, and other local dev workflows documented in this repo.

| Guide | Description |
| ----- | ----------- |
| [jest-test shortcut](./zshrc-jest-test-shortcut.md) | zsh helper for running Jest — paths, name patterns, and snapshot updates |
| [Git workflow shortcuts](./zshrc-git-workflow-shortcuts.md) | zsh aliases — sync `origin/main` with rebase, clear Jest cache, prune merged branches |
| [Git SSH — multiple accounts (macOS)](./git-ssh-multiple-accounts-macos.md) | Separate SSH keys for personal and work GitHub accounts |
