---
name: fix-ci
description: Diagnose and fix GitHub Actions CI failures by fetching failed run logs, applying fixes, and pushing. Trigger when CI is red, a workflow has failed, the build is broken, or the user says "fix ci", "ci is broken", or "pipeline failed".
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - Edit
  - Agent
---

# Fix CI

Diagnose and fix CI failures from GitHub Actions.

## Delegation

Work in the main session by default. When the investigation is heavy (long logs, several failing jobs, unfamiliar code), dispatch the `marevol:code-investigator` subagent with the `Agent` tool and keep the fix in the main session.

## Instructions

1. **Fetch the latest failed run**
   Run `gh run list --status failure --limit 1 --json databaseId,name,headBranch,conclusion,event,createdAt` to find the most recent failed run.
   - Extract the run ID from the result
   - If no failed runs are found, inform the user and stop
   - If the user specified a particular run ID or branch, use that instead

2. **Get failure logs**
   Run `gh run view <run-id> --log-failed` to retrieve the logs for the failed steps.
   - If the output is very large, focus on the last 200 lines per failed job
   - Note which job(s) and step(s) failed
   - Identify the workflow file path (e.g., `.github/workflows/<name>.yml`)

3. **Analyze the failure**
   - Identify the root cause across these categories: build errors (compilation/type/syntax), test failures (assertions, timeouts, flakiness), lint/format issues (ESLint, Prettier, Ruff, Black), dependency problems (missing packages, version conflicts, lockfile drift), environment issues (missing env vars, runtime versions, Docker build failures)
   - Trace which source files / configs are implicated, with file paths and line numbers
   - If you delegate, give `marevol:code-investigator` a self-contained prompt: the run ID, job and step names, relevant log excerpts, the workflow file and related config files, and the build system. Ask it to return `root_cause`, `affected_files` and `suggested_fix_direction`
   - Present the root-cause summary to the user before changing anything

4. **Apply the fix**
   - For dependency-related failures, check Dockerfiles, `requirements.txt`, `package.json`, lockfiles, and version pinning
   - For test failures, read the failing test and the code under test to understand the mismatch
   - For lint/format issues, run the formatter/linter with auto-fix if available (e.g., `npx eslint --fix`, `ruff check --fix`)
   - If multiple failures exist, address them one at a time in order of dependency
   - If the fix is unclear or risky, present the analysis and options to the user BEFORE making changes

5. **Verify locally**
   Run the same checks that failed in CI to confirm the fix works:
   - Re-run the specific test suite, build command, or lint check that failed
   - If the local environment cannot replicate the CI step exactly, note any differences
   - If verification fails, loop back to step 3 with the new evidence (dispatch `marevol:code-investigator` again if you delegated)

6. **Commit the fix**
   Stage the changed files and commit with the format:
   ```
   fix: <concise description of CI fix>
   ```

7. **Push to the current branch**
   Push the commit to the remote so CI re-runs on the fix.
