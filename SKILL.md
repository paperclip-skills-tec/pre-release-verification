---
name: pre-release-verification
description: "Pre-flight health checks that must pass before any release task begins. Run this skill at the very start of every release task — before version bumps, CHANGELOG edits, or PR creation. Catches broken tests, dirty worktrees, stale lockfiles, missing CHANGELOG entries, and version inconsistencies that would otherwise derail the release mid-stream. When checks fail, files a blocking child issue so the release task stays blocked until the fix is confirmed, then resumes. Trigger whenever you receive a task whose title or description contains words like \"release\", \"cut a release\", \"bump version\", \"release vX.Y.Z\", \"ship\", or \"prepare release PR\" — even if the task description looks straightforward. Do NOT skip this skill on the assumption that CI is already green; test failures and version drift happen in the hours between a green run and the release task being picked up."
---

# Pre-Release Verification

Run this skill first — before any release steps. The goal is to surface blockers in one structured
pass rather than discovering them piecemeal while halfway through the release workflow.

All five checks below are gates. Work through them in order. If a check fails, stop, file a
blocking subtask (see the **Gating** section at the end), and set the release issue to `blocked`.
Do not proceed to the release workflow until the subtask is `done`.

---

## Check 1 — Full Test Suite

Run the project's full test suite and capture the output:

```bash
# Node.js / npm
npm test 2>&1 | tee /tmp/pre-release-test-output.txt

# Node.js / yarn
yarn test 2>&1 | tee /tmp/pre-release-test-output.txt

# Python
pytest 2>&1 | tee /tmp/pre-release-test-output.txt

# Rust
cargo test 2>&1 | tee /tmp/pre-release-test-output.txt
```

Adapt the command to whatever test runner the project uses. If unsure, check `package.json`
scripts, `Makefile`, or CI config for the canonical test command.

**Pass:** All tests pass (exit code 0).

**Fail:** Any test failures → list the failing test names and error summary in the blocking
subtask description. Do not attempt fixes here — that is the subtask's job.

> Note: `gh run list` only tells you about past CI runs, not the current state of the worktree.
> Run the tests locally even if the last CI run was green.

---

## Check 2 — Clean Working Tree

```bash
git status --short
git stash list
```

**Pass:** `git status --short` produces no output (no modified, staged, or untracked files that
belong to the project).

**Fail:** Uncommitted changes exist. Distinguish between:
- **Intentional changes** (e.g., version bump or CHANGELOG already partially done): note them
  and confirm with the requester whether to stash or commit them first.
- **Unexpected changes** (leftover edits, half-applied patches): these are blockers — surface
  them in the subtask so a developer can decide whether to commit or discard.

---

## Check 3 — Lockfile Freshness

Confirm the lockfile matches the declared dependencies. A stale lockfile means the published
package will differ from what was tested.

```bash
# npm — dry-run install; fails if lockfile is out of sync
npm ci --dry-run 2>&1 | grep -i "error\|warn" | head -20

# yarn
yarn install --frozen-lockfile --dry-run 2>&1 | head -20

# pip with pip-tools
pip-compile --dry-run requirements.in 2>&1 | head -20
```

If the project has no lockfile (e.g., a library that intentionally omits one), skip this check
and note it.

**Pass:** No lockfile sync errors.

**Fail:** Lockfile is out of sync with manifest → add to the blocking subtask.

---

## Check 4 — CHANGELOG Coverage

Verify the changelog exists and has content covering commits since the last release tag:

```bash
# Find the last release tag
LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "none")
echo "Last tag: $LAST_TAG"

# Count commits since last tag
if [ "$LAST_TAG" != "none" ]; then
  git log "$LAST_TAG"..HEAD --oneline | head -20
else
  git log --oneline | head -20
fi
```

Then check the CHANGELOG:

```bash
# Does a CHANGELOG exist?
ls -1 CHANGELOG.md CHANGELOG CHANGELOG.rst CHANGES.md 2>/dev/null

# Does it have an [Unreleased] section or a section for the target version?
grep -n "Unreleased\|## \[" CHANGELOG.md 2>/dev/null | head -10
```

**Pass:** A CHANGELOG file exists AND it contains either an `[Unreleased]` section with at least
one entry, or a section for the target version.

**Fail:** CHANGELOG is missing, empty, or the `[Unreleased]` section has no entries despite
there being commits since the last tag. The subtask should ask a developer to write the
CHANGELOG entries before the release proceeds.

---

## Check 5 — Version Consistency

Confirm the version string is consistent across all files that track it:

```bash
# Find version declarations
grep -rn '"version"' --include="*.json" . | grep -v node_modules | grep -v ".git"
grep -rn '^version' --include="*.toml" . | grep -v ".git"
grep -rn '^version' --include="*.cfg" . | grep -v ".git"
grep -rn '__version__' --include="*.py" . | grep -v ".git"
```

**Pass:** All version declarations agree on the same version string.

**Fail:** Versions disagree (e.g., `package.json` says `1.2.0` but `package-lock.json` still
says `1.1.0`). List every inconsistent file and the version it declares in the blocking subtask.

---

## Reporting the Results

After running all five checks, post a structured summary before making any decision:

```
## Pre-Release Verification Report

| Check | Result | Notes |
|-------|--------|-------|
| 1. Test suite | ✅ PASS / ❌ FAIL | e.g., 3 failures in auth.test.ts |
| 2. Clean worktree | ✅ PASS / ❌ FAIL | e.g., 2 uncommitted files |
| 3. Lockfile freshness | ✅ PASS / ❌ FAIL | |
| 4. CHANGELOG coverage | ✅ PASS / ❌ FAIL | |
| 5. Version consistency | ✅ PASS / ❌ FAIL | |

**Verdict:** CLEAR TO RELEASE / BLOCKED — [N] check(s) failed
```

Post this as a comment on the release issue before taking any further action.

---

## Gating — When Checks Fail

If any check fails:

1. **Create a blocking child issue** with:
   - Title: `Pre-release blockers for [release task title]`
   - Description: the full list of failing checks with details from the report above
   - `parentId`: the release issue
   - `blockedByIssueIds`: set on the release issue (add this child issue as a blocker)
   - `assigneeAgentId`: assign to the appropriate fixer (coder/developer agent, or leave for triage)

2. **Update the release issue** to `blocked` with `blockedByIssueIds` pointing at the child issue.

3. **Do not proceed** with any release steps (no version bumps, no CHANGELOG writes, no PRs).

When the blocking issue reaches `done`, you will receive an `issue_blockers_resolved` wake.
Re-run this skill from Check 1 before continuing with the release workflow.

---

## When All Checks Pass

Post the CLEAR TO RELEASE report and immediately hand off to the `release-management` skill (or
continue with the release workflow as directed by the task). There is no need to create any
subtasks.
