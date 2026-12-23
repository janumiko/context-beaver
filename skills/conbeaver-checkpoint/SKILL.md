---
name: conbeaver-checkpoint
description: Save or resume a short private checkpoint for unfinished Git work when pausing, starting a fresh chat, or switching agents.
---

# Save or resume a task checkpoint

Use the current Git worktree as the source of truth. Use targeted commands such as `git rev-parse --show-toplevel`, `git status --short --branch`, and `git rev-parse --verify HEAD`. A branch can be unborn or HEAD detached. Record whichever state you actually observe.

## Save

1. Reuse the current task’s checkpoint if one is known. Otherwise choose a short lowercase task slug with letters, digits, and hyphens. Check for an existing note at that path before overwriting it. Pick a distinct slug if it describes another task.
2. Use the following Linux path convention. Substitute the current task’s slug for `task-slug`.

   ```sh
   root=$(git rev-parse --show-toplevel) || exit 1
   key=$(printf '%s' "$root" | sha256sum | cut -d ' ' -f 1)
   state_dir="${XDG_STATE_HOME:-$HOME/.local/state}/conbeaver/checkpoints/$key"
   checkpoint="$state_dir/task-slug.md"
   ```

3. Use a restrictive umask such as `077`. Create the directory and write Markdown to a temporary file in it, then rename it over the checkpoint after the write succeeds. Keep one current note. If the private state directory falls outside your write permissions, request access for that write or return the Markdown and intended path in chat.
4. Include `Worktree` with the exact root path, `Task`, `Branch and HEAD`, `Decisions`, `Verified`, and `Next action`. Add a blocker only if present. For a release, record local build, push, and live verification independently. Keep the note to about 20 lines. Use paths, commands, and observed results. Omit credentials, raw logs, and unrelated chat history.
5. Return the path and offer a copyable prompt. “Read the checkpoint at <absolute path>, confirm the Git worktree and HEAD, and resume the next action.” Leave the current chat open.

## Resume

Read only the checkpoint the user supplied or chose. Compare its `Worktree` with the current Git root before acting. If they differ, surface the mismatch and wait for the user to select the intended checkout. If HEAD or the working tree has changed, verify what happened and adjust the pending action. Read linked repo docs as needed. A checkpoint records prior work and does not authorize a new push, deploy, or configuration change.
