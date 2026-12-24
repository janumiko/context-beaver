# Context Beaver

Context Beaver helps coding agents work more efficiently and use fewer tokens. It helps you find repeated work, noisy output, and gaps in handoffs, then turn verified fixes into reusable workflows.

## Approach

- Let the harness handle sessions, compaction, and approvals. Keep the skills and checkpoint format portable across models.
- Start with native commands and simple defaults. Let the agent adapt to the repo and turn proven, repeatable steps into small scripts only when needed.
- Review why a change helps and what the tests preserve. Keep durable knowledge in existing repo docs and overwrite task checkpoints as work progresses.

## Get started

Install [Codex](https://learn.chatgpt.com/docs/app) and [Git](https://git-scm.com/downloads). Setup uses Bash, GNU coreutils, and diffutils. On Debian or Ubuntu, install the shell dependencies with `sudo apt install bash git coreutils diffutils`. Use a Git build with SHA-256 repository support for this clone.

```sh
git clone https://github.com/janumiko/context-beaver.git
cd context-beaver
./setup /path/to/your/project
```

`./setup` copies the Context Beaver skills into the target Git worktree’s `.agents/skills/`. Rerunning it accepts identical copies and stops if an existing skill differs. Review the copied files before committing them to share with your team. To remove the installation, remove the copied directories listed in [skills](skills).

Open a new Codex chat in your project and invoke the skill for the task.

- **`$conbeaver-checkpoint`** saves or resumes a short handoff with the verified state and next action.
- **`$conbeaver-workflow-review`** runs in Plan mode. It compares a real command before and after, checks that the diagnostic and exit status survive, and proposes a small diff for review.

To try the skills in Context Beaver itself, open this checkout in Codex. Its [skill discovery directory](.agents/skills) links to the canonical [skill sources](skills). External projects get portable copies that work independently of this checkout. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills)

## Support and optional tools

Keep project-specific build and release instructions in the project that uses them. Context Beaver’s recipes are optional examples you can adapt.

The pilot supports **local Codex on Linux**. Checkpoints live under `${XDG_STATE_HOME:-$HOME/.local/state}/conbeaver/checkpoints/`, outside the checkout.

The [Git status](recipes/git-status.md) and [Go test](recipes/go-test.md) recipes run on demand. Use [ripgrep](https://github.com/BurntSushi/ripgrep) for text and [jq](https://jqlang.org/download/) for JSON as needed. [Go](https://go.dev/doc/install) is only needed for the Go test recipe. If native shell output is still noisy, try the [Apache-2.0 RTK OSS edition](https://github.com/rtk-ai/rtk/blob/develop/docs/guide/resources/editions.md) as an optional standalone tool.

## Contributing

GitHub loads the [PR template](.github/pull_request_template.md). To enable the [commit template](.github/commit-template.txt) for this checkout, run the following command.

```sh
git config --local commit.template "$(git rev-parse --show-toplevel)/.github/commit-template.txt"
```

[Apache-2.0](LICENSE)
