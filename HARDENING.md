<!-- markdownlint-disable -->

# Hardening Report: check-spelling--checkout-merge/v0.0.8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **check-spelling--checkout-merge/v0.0.8** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the composite step's run: line puts GitHub Actions expressions straight into the shell command: `run: ${{ github.action_path }}${{ !endsWith(github.action_path, '/') && '/' || ''}}merge`. The template substitutes the value before any shell quoting happens. Fix: use the runner env var instead, e.g. `run: "$GITHUB_ACTION_PATH/merge"`.

Locations:

- `action.yml:45`

### github-env-injection (severity: high)

The `merge` script runs from the composite action's run: step. Its report_failure() writes `echo "message=$1" >> "$GITHUB_OUTPUT"` with no newline stripping. $1 contains values from inputs: $INPUT_PATH, $INPUT_BASE_REF and $INPUT_HEAD_REF (for example "Can't get head_ref ($INPUT_HEAD_REF)..."). A newline in any of these values could inject extra output key=value entries. Fix: sanitize first, e.g. `safe=$(printf '%s' "$1" | tr -d '\n\r'); echo "message=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `merge:71`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a8f684a..c3e19f7 100644
--- a/action.yml
+++ b/action.yml
@@ -34,6 +34,23 @@ outputs:
 runs:
   using: composite
   steps:
     - id: merge
       shell: bash
       env:
@@ -42,4 +59,5 @@ runs:
         INPUT_PATH: ${{ inputs.path }}
         INPUT_DO_NOT_REPORT: ${{ inputs.do_not_report }}
         GH_TOKEN: ${{ github.token }}
-      run: ${{ github.action_path }}${{ !endsWith(github.action_path, '/') && '/' || ''}}merge
+        ACTION_PATH: ${{ github.action_path }}
+      run: "$ACTION_PATH/merge"

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed merge without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/merge b/merge
index 166fdda..bff0dcd 100755
--- a/merge
+++ b/merge
@@ -68,7 +68,8 @@ wrap_in_backticks() {
 report_failure() {
     echo "MERGE_FAILED=1" >> "$GITHUB_ENV"
     echo 'status=failed' >> "$GITHUB_OUTPUT"
-    echo "message=$1" >> "$GITHUB_OUTPUT"
+    safe_message=$(printf '%s' "$1" | tr -d '\n\r')
+    echo "message=$safe_message" >> "$GITHUB_OUTPUT"
     if [ -z "$INPUT_DO_NOT_REPORT" ]; then
         echo "::error ::$1"
         if [ -f "$GITHUB_STEP_SUMMARY" ]; then

```

Locations:

- `merge`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

I fixed both findings and re-applied the two earlier fixes. I haven't run the action to test them.

- action.yml: the `run:` line no longer has `${{ github.action_path }}` written straight into the shell command. The path now goes through an `ACTION_PATH` variable in the step's `env:` block, and the step runs `"$ACTION_PATH/merge"` in quotes. This is the same as the earlier fix.
- merge: `report_failure` now removes newlines and carriage returns from the message before writing it to `$GITHUB_OUTPUT`. That stops a value containing a newline from adding extra output entries. This matches the earlier patch.

