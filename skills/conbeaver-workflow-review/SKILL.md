---
name: conbeaver-workflow-review
description: Review a noisy command or recurring repo workflow in plan mode, measure a compact alternative, and propose a reusable change for human review.
---

# Review one repo workflow

1. Start with one real command or recurring instruction that caused friction. Identify its directory, relevant flags, and which outputs the next decision needs. Use a bounded sample or a synthetic fixture when the original output contains private information.
2. Explore alternatives using the project’s existing tools, compact output options, or a small reusable script if needed. Choose the simplest approach that preserves the required result, diagnostics, and exit status. Avoid prescribing a specific tool.
3. Compare equivalent invocations with a representative success and failure. Record the tool version, test date, output byte count, result, and exit status. Check that the shorter output retains the diagnostic and location needed to act. Keep a way to inspect the full result locally. For end-to-end trials, record the harness, model, and available usage separately from the proposed command.
4. In plan mode, present the original friction, the before-and-after evidence, and a small proposed diff. Prefer updating an existing repo doc, command, or skill. Promote only knowledge likely to matter again. Keep raw logs, transcripts, and generated checkpoint text out of Git.
5. After review, apply the accepted change and rerun its checks. Use Go or Python only if an existing tool leaves a repeatable gap. Keep shared rules model-independent unless a reproduced difference requires an override.
