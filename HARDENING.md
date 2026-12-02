<!-- markdownlint-disable -->

# Hardening Report: check-spelling--checkout-merge/v0.0.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **check-spelling--checkout-merge/v0.0.9** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) is violated: a GitHub Actions expression is substituted straight into the composite step's run: string. The offending line is `run: ${{ github.action_path }}${{ !endsWith(github.action_path, '/') && '/' || ''}}merge`. Any `${{ ... }}` inside a run: block counts as a finding, whatever context it reads from. Fix: use the runner-provided env var with quotes instead, e.g. `run: "$GITHUB_ACTION_PATH/merge"`.

Locations:

- `action.yml:45`

### github-env-injection (severity: high)

The merge script is run by the composite step. In it, report_failure() runs `echo "message=$1" >> "$GITHUB_OUTPUT"`, and $1 is built from workflow-controlled inputs: INPUT_PATH, INPUT_BASE_REF and INPUT_HEAD_REF, e.g. "Can't get history for base_ref ($INPUT_BASE_REF)...". Their newlines are never stripped. A value containing a newline can add extra key=value lines to the step outputs (for example, overwriting `status`). Fix: strip newlines just before the write, e.g. `safe=$(printf '%s' "$1" | tr -d '\n\r'); echo "message=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `merge:71`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I fixed both findings. Nothing was run or tested here.

- **script-injection (action.yml):** the run: line no longer has `${{ }}` expressions in it. It now runs `"${GITHUB_ACTION_PATH%/}/merge"`. This uses the path the runner sets, and the `%/` drops a trailing slash the same way upstream's `endsWith(..., '/')` check did. The env block was already fine and is unchanged.
- **github-env-injection (merge):** in `report_failure`, the message is now stripped of newlines and carriage returns before it is written to `$GITHUB_OUTPUT`. A base_ref, head_ref or path value containing a newline can no longer add extra output lines, such as a fake `status`. The `::error` annotation and the step summary still show the original message.

