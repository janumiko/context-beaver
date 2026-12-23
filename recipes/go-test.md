# Go test output

Use `go test -count=1 ./...` for a fresh test run. Keep the exit status. Save its full output when it is long and inspect the failing package or test first. For more detail, rerun the failing package with `-run` and `-v`. Use `go test -json` when a caller needs machine-readable events.

| Baseline | Compact |
| --- | --- |
| `go test -count=1 -v ./...` | `go test -count=1 ./...` |

Try both forms against the same code and build environment. A passing package should still be identifiable. A deliberately failing test should retain its name, source location, and diagnostic. Skipped tests or successful test-by-test logs can require verbose output. Preserve those when they matter to the task.

## Pilot result

On 2026-12-23 with Go 1.26.1 on Linux amd64, a synthetic package with one test emitting 15 log lines gave these results. Byte counts combine stdout and stderr.

| Case | Verbose | Compact | Exit status |
| --- | ---: | ---: | ---: |
| Pass | 1,131 | 40 | 0 |
| Fail | 1,192 | 142 | 1 |

The compact failure still reported the failing test name, source location, and diagnostic.
