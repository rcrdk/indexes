# 📇 Indexes

Short guides for my terminal and Git setup, and a map of the tools I use every day.

![Zsh](https://img.shields.io/badge/Zsh-05122A?style=flat&logo=zsh&logoColor=F15A24)
![Git](https://img.shields.io/badge/Git-05122A?style=flat&logo=git&logoColor=F05032)
![macOS](https://img.shields.io/badge/macOS-05122A?style=flat&logo=apple&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-05122A?style=flat&logo=jest&logoColor=C21325)

## ⚙️ Guides

| Guide | What it solves |
| ----- | -------------- |
| [Two GitHub accounts on one Mac](./git-ssh-multiple-accounts-macos.md) | Personal and work accounts with separate SSH keys. Each repository uses the right one, with no manual switching |
| [Git shortcuts](./zshrc-git-workflow-shortcuts.md) | Update from `main` with a rebase, and delete branches that are already merged |
| [Jest shortcut](./zshrc-jest-test-shortcut.md) | Run the tests of one file or folder, including Next.js paths such as `app/(shop)/[id]` |

A quick look at the shortcuts:

```bash
git-pull-main                              # fetch, then rebase on origin/main
repo-clean                                 # clear the Jest cache and delete merged branches
jest-test 'app/(shop)/products/[slug]'     # run only the tests in this folder
```

Each guide has the code to copy into your `~/.zshrc` or SSH config.

> [!NOTE]
> `jest-test` also updates snapshots. Check the diff before you commit.

## 🧰 My other tools

| Repository | What it has |
| ---------- | ----------- |
| [agent-kit](https://github.com/rcrdk/agent-kit) | A ready-to-copy `.claude/` folder for Claude Code: skills, rules, review agents and a Git guard |
| [utils](https://github.com/rcrdk/utils) | React hooks, TypeScript helpers and Next.js wrappers to copy between projects |
| [dev-toolbox-extension](https://github.com/rcrdk/dev-toolbox-extension) | A browser extension that clears site data, tests an app as another user and copies branch names from GitHub issues |

Setup I reuse in new projects: [ESLint, Prettier, Husky and commitlint](https://github.com/rcrdk/utils/blob/main/README-DX.md) · [VS Code](https://github.com/rcrdk/utils/blob/main/.vscode/README.md)

## 📄 License

[MIT](LICENSE).
