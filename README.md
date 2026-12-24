# Context Beaver

Context Beaver helps coding agents work more efficiently and use fewer tokens. It helps you find repeated work, noisy output, and gaps in handoffs, then turn verified fixes into reusable workflows.

## Approach

- Let the harness handle sessions, compaction, and approvals. Keep the skills and checkpoint format portable across models.
- Use RTK OSS for supported noisy commands and preserve native output when the workflow needs it. Let the agent adapt to the repo and automate proven, repeatable steps when needed.
- Review why a change helps and what the tests preserve. Keep durable knowledge in existing repo docs and overwrite task checkpoints as work progresses.

## Get started

Install [Codex](https://learn.chatgpt.com/docs/app) and [Git](https://git-scm.com/downloads). Setup uses Bash and the standard shell tools on Linux and macOS. Checkpoint paths use `sha256sum` or `shasum`. Use a Git build with SHA-256 repository support for this clone.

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

## Checkpoint storage

Checkpoints are stored outside the checkout by default. Choose a directory on any machine by setting `CONBEAVER_STATE_DIR` in the environment Codex runs in. For desktop launches, you can instead put one absolute directory path on a single line in `~/.config/conbeaver/state-dir` (or `$XDG_CONFIG_HOME/conbeaver/state-dir` when set). Use a path such as `/absolute/path/to/beaver-state` in that file. The environment variable takes precedence.

If neither is set, Context Beaver uses `$XDG_STATE_HOME/conbeaver` when available, `~/.local/state/conbeaver` on Linux, and `~/Library/Application Support/Context Beaver` on macOS. The skill adds `checkpoints/` and a worktree-specific directory under the selected location. Existing checkpoints can still be opened by their saved path.

## Support and command output

Context Beaver is designed for local Codex on Linux and macOS.

For noisy commands, use the Apache-2.0 **RTK OSS** build. Download the `rtk-oss` asset for your operating system and architecture, verify its published checksum, and put `rtk` on your `PATH`. Try `rtk git status` for a supported command. [RTK releases](https://github.com/rtk-ai/rtk/releases) · [RTK OSS editions and installation](https://github.com/rtk-ai/rtk/blob/develop/docs/guide/resources/editions.md)

Use the native command when you need exact diagnostics, machine-readable output, or a command RTK does not handle. The workflow-review skill checks that a shorter command preserves the result, exit status, and diagnostics you need. Keep build and release instructions with the project that uses them.

## Contributing

GitHub loads the [PR template](.github/pull_request_template.md). To enable the [commit template](.github/commit-template.txt) for this checkout, run the following command.

```sh
git config --local commit.template "$(git rev-parse --show-toplevel)/.github/commit-template.txt"
```

[Apache-2.0](LICENSE)
