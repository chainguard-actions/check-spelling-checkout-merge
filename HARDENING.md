<!-- markdownlint-disable -->

# Hardening Report: check-spelling--checkout-merge/v0.0.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **check-spelling--checkout-merge/v0.0.6** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: the composite step's run: block puts a GitHub Actions expression straight into the shell command: `run: ${{ github.action_path }}/merge`. The value is substituted into the script text before bash runs it, and it is also unquoted, so bash splits it on whitespace and expands glob characters in the path. Fix: use the runner-provided env var, quoted: `run: "$GITHUB_ACTION_PATH/merge"`.

Locations:

- `action.yml:45`

### github-env-injection (severity: high)

The merge script's report_failure() writes `echo "message=$1" >> "$GITHUB_OUTPUT"` without sanitizing it. Its callers build $1 from workflow-controlled inputs: INPUT_PATH, INPUT_BASE_REF and INPUT_HEAD_REF (from inputs.path, inputs.base_ref and inputs.head_ref), plus GITHUB_ACTION_REPOSITORY. A value containing a newline can add extra key=value lines to the step outputs. Fix: strip CR/LF just before the write, e.g. `safe=$(printf '%s' "$1" | tr -d '\n\r'); echo "message=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `merge:45`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b3d972f..c3e19f7 100644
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
-      run: ${{ github.action_path }}/merge
+        ACTION_PATH: ${{ github.action_path }}
+      run: "$ACTION_PATH/merge"

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed merge without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/merge b/merge
index 9a334d0..f69e7ef 100755
--- a/merge
+++ b/merge
@@ -42,13 +42,12 @@ install_gh() {
 report_failure() {
     echo "MERGE_FAILED=1" >> "$GITHUB_ENV"
     echo 'status=failed' >> "$GITHUB_OUTPUT"
-    echo "message=$1" >> "$GITHUB_OUTPUT"
+    safe_message=$(printf '%s' "$1" | tr -d '\n\r')
+    echo "message=$safe_message" >> "$GITHUB_OUTPUT"
     if [ -z "$INPUT_DO_NOT_REPORT" ]; then
-        echo "::error ::$1"
+        echo "::error ::$safe_message"
         if [ -f "$GITHUB_STEP_SUMMARY" ]; then
-            echo "# checkout-merge failed
-
-:x: $1" >> "$GITHUB_STEP_SUMMARY"
+            printf '# checkout-merge failed\n\n:x: %s\n' "$safe_message" >> "$GITHUB_STEP_SUMMARY"
         fi
     fi
     exit 0

```

Locations:

- `merge`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

action.yml: the step no longer runs `${{ github.action_path }}/merge`. It now runs `"$GITHUB_ACTION_PATH/merge"`, which uses the variable the runner already sets, in quotes. merge: report_failure() now removes CR and LF from the message before it writes it to GITHUB_OUTPUT. It also uses the cleaned message in the ::error annotation, and writes the step summary with printf. Both changes from the previous harden are back in place. Nothing was run or tested after the edits.

