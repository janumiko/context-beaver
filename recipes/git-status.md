# Git status

Use `git status --short --branch` for routine orientation. If you need the exact paths within untracked directories, add `--untracked-files=all`. For scripts, request `--porcelain=v1` or `--porcelain=v2` and keep that output in its documented format.

## Pilot result

On 2026-12-23 with Git 2.43.0 and RTK OSS 1.4.0 on Linux amd64, the fixture had a modified tracked file and 60 untracked files across two directories. All three commands identified the branch, modified file, and untracked directories.

| Command | Output bytes | Exit status |
| --- | ---: | ---: |
| `git status` | 371 | 0 |
| `git status --short --branch` | 44 | 0 |
| `rtk git status` | 43 | 0 |

Outside a worktree, both Git and RTK reported that the directory was outside a Git repo and exited with status 128. Native short status is the default recipe given the similar output size.
