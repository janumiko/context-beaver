# Context Beaver

Context Beaver helps coding agents work more efficiently, use fewer tokens, and carry useful knowledge between sessions, agents, and models.

## Approach

- **Work with the harness.** Let the harness handle sessions, compaction, approvals, and its own features.
- **Adapt to the project.** Use skills to improve recurring workflows and build reusable project-specific solutions. Choose tools based on what works, not a prescribed toolchain.
- **Keep humans in the loop.** Use Plan mode or an equivalent planning workflow to review and verify improvements before adopting them. Keep decisions and proven workflows transferable between agents.

## Get started

Context Beaver provides portable skills. Install them using your harness's skill discovery mechanism.

For harnesses that discover skills in `.agents/skills/`, use the setup helper on Linux or macOS. It requires Bash, standard shell tools, and [Git](https://git-scm.com/downloads) with SHA-256 repository support.

```sh
git clone https://github.com/janumiko/context-beaver.git
cd context-beaver
./setup /path/to/your/project
```

Setup copies the skills into your Git worktree. Rerunning it accepts identical copies and stops if an existing skill differs. For harnesses using another discovery path, copy the directories from [skills](https://github.com/janumiko/context-beaver/blob/main/skills) into that path instead.

## Skills

- **`conbeaver-checkpoint`** saves or resumes a concise handoff with verified progress and the next action.
- **`conbeaver-workflow-review`** reviews an existing workflow, verifies an improvement, and proposes a reusable change for human review.

Invoke the skills using your harness's preferred mechanism. Adapt the resulting workflows to the project and document durable knowledge there.

## Checkpoint storage

Checkpoints live outside the Git worktree. The path helper requires `sha256sum` or `shasum`.

Choose a storage location using:

1. The `CONBEAVER_STATE_DIR` environment variable.
2. An absolute path on one line in `~/.config/conbeaver/state-dir` (or `$XDG_CONFIG_HOME/conbeaver/state-dir`).

If neither is configured, the default is:

- `$XDG_STATE_HOME/conbeaver`, when set to an absolute path.
- Linux: `~/.local/state/conbeaver`.
- macOS: `~/Library/Application Support/Context Beaver`.

Checkpoints are separated by worktree under the selected location. Existing checkpoints can still be opened by their saved path.

## Contributing

Use the [PR template](https://github.com/janumiko/context-beaver/blob/main/.github/pull_request_template.md). Enable the [commit template](https://github.com/janumiko/context-beaver/blob/main/.github/commit-template.txt) for this checkout:

```sh
git config --local commit.template "$(git rev-parse --show-toplevel)/.github/commit-template.txt"
```

[Apache-2.0](https://github.com/janumiko/context-beaver/blob/main/LICENSE)
