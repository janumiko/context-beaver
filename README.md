# Context Beaver

Two skills for local Codex sessions on Linux. Save a private checkpoint when you want to resume in a fresh chat, or review a noisy command and propose a smaller, verified alternative.

## Get started

Install [Codex](https://learn.chatgpt.com/docs/app) and [Git](https://git-scm.com/downloads). Setup uses Bash, GNU coreutils, and diffutils. On Debian or Ubuntu, install the shell dependencies with `sudo apt install bash git coreutils diffutils`. Use a Git build with SHA-256 repository support for this clone.

```sh
git clone https://github.com/janumiko/context-beaver.git
cd context-beaver
./setup /path/to/your/project
```

`./setup` copies the two skills into the target Git worktree’s `.agents/skills/`. Rerunning it accepts identical copies and stops if an existing skill differs. Review the copied files before committing them to share with your team. To remove the installation, remove the two `conbeaver-*` directories it added.

Open a new Codex chat in your project and invoke the skill for the task.

- **`$conbeaver-checkpoint`** saves or resumes a short handoff with the verified state and next action.
- **`$conbeaver-workflow-review`** runs in Plan mode. It compares a real command before and after, checks that the diagnostic and exit status survive, and proposes a small diff for review.

To try the skills in Context Beaver itself, open this checkout in Codex. Its [skill discovery directory](.agents/skills) links to the canonical [skill sources](skills). External projects get portable copies that work independently of this checkout. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills)

## Approach

- Let the harness handle sessions, compaction, and approvals. Keep the skills and checkpoint format portable across models.
- Start with native commands and simple defaults. Let the agent adapt to the repo and turn proven, repeatable steps into small scripts only when needed.
- Review why a change helps and what the tests preserve. Keep durable knowledge in existing repo docs and overwrite task checkpoints as work progresses.

## Support and optional tools

The pilot supports **local Codex on Linux**. Checkpoints live under `${XDG_STATE_HOME:-$HOME/.local/state}/conbeaver/checkpoints/`, outside the checkout.

The [Git status](recipes/git-status.md), [Go test](recipes/go-test.md), and [Hugo release](recipes/hugo-release-check.md) recipes run on demand. Use [ripgrep](https://github.com/BurntSushi/ripgrep) for text and [jq](https://jqlang.org/download/) for JSON as needed. [Go](https://go.dev/doc/install) and [Hugo](https://gohugo.io/installation/) are only needed for their respective workflows. If native shell output is still noisy, try the [Apache-2.0 RTK OSS edition](https://github.com/rtk-ai/rtk/blob/develop/docs/guide/resources/editions.md) as an optional standalone tool.

## Contributing

GitHub loads the [PR template](.github/pull_request_template.md). To enable the [commit template](.github/commit-template.txt) for this checkout, run the following command.

```sh
git config --local commit.template "$(git rev-parse --show-toplevel)/.github/commit-template.txt"
```

[Apache-2.0](LICENSE)
