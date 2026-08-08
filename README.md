# 📇 Indexes

Personal catalog of tools, configs, and workflows I use day to day. Each entry links upstream — this repo is the map, not the source.

---

## 🤖 AI Tools

Shared agent config for rcrdk TypeScript/React repos lives in **[agent-kit](https://github.com/rcrdk/agent-kit)** — Cursor/Claude rules (`.mdc`), workflow **personas**, `/rcrdk-*` slash commands, bundled **skills** (`SKILL.md`), bootstrap script, and docs for the wider stack (Codebase Memory MCP, Superpowers, Karpathy Guidelines).

| Resource | Description |
| -------- | ----------- |
| [agent-kit](https://github.com/rcrdk/agent-kit) | Rules (flat `rules/*.mdc` — every rule applies to every consumer), `personas/`, commands, bundled `skills/`, `setup-consumer.mjs`, templates |
| [agent-kit README](https://github.com/rcrdk/agent-kit/blob/main/README.md) | Quick start, personas, slash commands, skills wiring, ecosystem, consumer layout |
| [Foundations](https://github.com/rcrdk/agent-kit/blob/main/docs/foundations.md) | How rules, personas, commands, and skills fit together |
| [Flows and adoption](https://github.com/rcrdk/agent-kit/blob/main/docs/flows-and-adoption.md) | Strict/Lean pipelines and rollout into a repo |

**Personas** — role agents symlinked into `.cursor/agents` and `.claude/agents`, invoked as slash commands:

| Persona | Purpose |
| ------- | ------- |
| `/plan` · `/do` | Plan with steps and handoff; implement the plan directly |
| `/review` · `/secure` | Critical code review; vulnerability, auth, and data-exposure gate |
| `/debug` · `/test` | Diagnose errors and hard-to-reproduce issues; write tests and edge cases |
| `/refactor` · `/architect` | Behavior-preserving cleanup; system design and structure |
| `/git` · `/doc` | Branches, semantic commits, PRs, conflicts; technical docs and JSDoc |
| `/devops` · `/sre` | CI/CD and deploy platform; observability, incidents, post-mortems |
| `/product` · `/data` | Prioritization and problem framing; data modeling, pipelines, quality |
| `/intake` · `/restart` | Generate `project.mdc` from README; restart local services and free ports |

**Slash commands** (all repos that vendor agent-kit):

| Command | Purpose |
| ------- | ------- |
| `/rcrdk-setup-agent-kit` | Bootstrap or refresh agent-kit — submodule add/update, scripts, gitignore, symlinks |
| `/rcrdk-setup-dx` | Install selected DX from rcrdk/utils — ESLint, Prettier, TS, EditorConfig, VS Code, Husky |
| `/rcrdk-index-codebase` | Index/reindex with Codebase Memory MCP |
| `/rcrdk-commit-unstaged` | Small Conventional Commits from unstaged/untracked changes |
| `/rcrdk-review-rules` | Review branch diff against project rules |
| `/rcrdk-fix-tests` | Fix broken tests only |
| `/rcrdk-full-delivery` | Strict pipeline in one request — plan, code, debug, tests, review, security |
| `/rcrdk-hotfix` | Lean mode — implement + debug + light review |
| `/rcrdk-debug-and-fix` | Root-cause diagnosis plus a minimal fix |
| `/rcrdk-dual-review` | Code review + security pass before a sensitive merge |
| `/rcrdk-document-commit` | Focused docs plus a conventional commit message |
| `/rcrdk-honest-close` | Honest close — symptom/cause/evidence triad and delivery summary |
| `/rcrdk-platform-pipeline` | CI/CD or deploy-only change (DevOps focus) |
| `/rcrdk-prod-incident` | Production incident — SRE triage and next steps |

**Skills** — symlinked into `.cursor/skills` and `.claude/skills` via `pnpm setup:agents`:

| Skill | Source | Notes |
| ----- | ------ | ----- |
| [Karpathy Guidelines](https://github.com/rcrdk/agent-kit/blob/main/skills/karpathy-guidelines/SKILL.md) | Bundled in agent-kit | Behavioral guidelines — minimal diffs, verifiable success criteria |
| [Bundled skill set](https://github.com/rcrdk/agent-kit/blob/main/skills/README.md) | Bundled in agent-kit | `tdd`, `clean`, `debugger`, `code-reviewer`, `logic-reviewer`, `security-reviewer`, `performance`, `interviewer`, `evidence-verifier` |
| [Superpowers](https://github.com/obra/superpowers) | Optional submodule (`.agents/superpowers`) | Brainstorming, TDD, planning, subagent workflows |
| Payment / marketing / design skills | Optional submodules under `.agents/` | Asaas, AbacatePay, marketingskills, emil-skills, etc. |

**Consumers** — vendored at `.agents/agent-kit`, symlinks via `pnpm setup:agents`:

| Repo | Project key | Skills layout | Notes |
| ---- | ----------- | ------------- | ----- |
| [rcrdk/utils](https://github.com/rcrdk/utils) | `utils` | `agents/skills/` | Rules, personas, commands, bundled skills |

Edit rules, commands, and bundled skills in **agent-kit**, not in consumer repos. Bump the submodule SHA in each consumer after agent-kit changes.

---

## 🧰 Utilities

Day-to-day helpers from [rcrdk/utils](https://github.com/rcrdk/utils) — TS/React utilities, scripts, and DX tooling. Agent rules come from [agent-kit](https://github.com/rcrdk/agent-kit) (not defined in utils).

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
| [Agent setup](https://github.com/rcrdk/utils/blob/main/README-AGENTS.md) | agent-kit submodule, symlinks, and `agents/` layout |
| [Agent guide](https://github.com/rcrdk/utils/blob/main/AGENTS.md) | Conventions, commands, Next.js docs index |
| [Rules index](https://github.com/rcrdk/utils/blob/main/agents/README.md) | Symlinks to agent-kit — edit upstream, not in utils |
| [Editor setup](https://github.com/rcrdk/utils/blob/main/.vscode/README.md) | VS Code / Cursor — extensions, aliases, Tailwind IntelliSense |

---

## ⚙️ Workflows

Shell aliases, Git SSH setup, and other local dev workflows documented in this repo.

| Guide | Description |
| ----- | ----------- |
| [jest-test shortcut](./zshrc-jest-test-shortcut.md) | zsh helper for running Jest — paths, name patterns, and snapshot updates |
| [Git workflow shortcuts](./zshrc-git-workflow-shortcuts.md) | zsh aliases — sync `origin/main` with rebase, clear Jest cache, prune merged branches |
| [Git SSH — multiple accounts (macOS)](./git-ssh-multiple-accounts-macos.md) | Separate SSH keys for personal and work GitHub accounts |
| [GitHub CLI — multiple accounts](./github-cli-multiple-accounts.md) | `gh-personal` / `gh-myside` aliases via `GH_CONFIG_DIR` — which alias agents must use |
