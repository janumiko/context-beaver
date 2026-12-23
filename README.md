# Context Beaver

Context Beaver helps coding agents resume work and improve noisy repo workflows. The pilot supports local Codex sessions on Linux. Its skills and checkpoint format are plain Markdown so another harness can reuse them.

## Try it in Codex

Open this checkout as a local Codex project. Codex discovers the two skills through the links in `.agents/skills/`. If you just added the links, start a new chat.

- Use `$conbeaver-checkpoint` to save a short handoff for a task or resume from one. The skill returns a prompt you can paste into a fresh chat. Keep using the current chat if you prefer.
- Use `$conbeaver-workflow-review` in Plan mode when a command floods the chat or the agent repeatedly rediscovers the same project instruction. Ask for the proposed diff and its before-and-after checks.

To use the skills in another repo, link the two directories from [skills](skills) into that repo’s `.agents/skills/` directory, using absolute link targets. For user-wide discovery on Linux, put those links in `~/.agents/skills/`. Choose one scope and inspect any existing links before adding yours. To remove the integration, remove the links. A fresh chat can also follow the checkpoint prompt directly.

## Where things live

| What | Where |
| --- | --- |
| Current task state | One private checkpoint under `${XDG_STATE_HOME:-$HOME/.local/state}/conbeaver/checkpoints/` for each task and Git worktree. |
| Durable repo knowledge | The consuming repo’s existing docs and skills. Keep `AGENTS.md` short and link to detail. Review changes in Git. |
| Reusable output recipes | [recipes](recipes) for portable recipes. Keep repo-specific variants with the project that uses them. |

Keep native Codex compaction enabled. Save a checkpoint when a decision, blocker, or verified result changes. The next chat needs the checkpoint path and the relevant repo files. Tool logs and transcripts stay local.

## Output tools

Start with native command options. Try the [Git status](recipes/git-status.md), [Go test](recipes/go-test.md), or [Hugo release check](recipes/hugo-release-check.md) recipe. Review proposed changes before adopting a recipe, including whether it preserves failure diagnostics, exit status, and access to raw output.

If common terminal commands still produce too much output, try the [Apache-2.0 RTK OSS edition](https://github.com/rtk-ai/rtk/blob/develop/docs/guide/resources/editions.md) as a separately installed tool. Use an upstream asset named `rtk-oss-<target>` and check its published checksum. Call `rtk` explicitly during a trial. The native command remains available. Record the exact tool version and edition with any measurements. Use the same recipe across models unless a repeatable result warrants a change.

## Contributing

GitHub loads the [pull request template](.github/pull_request_template.md) for new PRs. To enable the matching [commit template](.github/commit-template.txt) for this checkout, run the following command.

```sh
git config --local commit.template "$(git rev-parse --show-toplevel)/.github/commit-template.txt"
```

Licensed under [Apache-2.0](LICENSE).
