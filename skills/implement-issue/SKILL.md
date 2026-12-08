---
name: implement-issue
description: >-
  Fetch a GitHub issue, implement its requirements and tests in a feature
  branch, and open a linked draft PR. Use when the user asks to implement,
  solve, or work on a specific GitHub issue.
---
# Implement Issue

## Quick Start

1. Read the target issue with `gh issue view <number>`.
2. Create a feature branch, implement with tests, verify, and open a draft PR.

## Workflow

1. **Inspect the Issue**
   - Run `gh issue view <number> --json title,body,labels,comments` (or `gh issue view <number>`).
   - Extract requirements, acceptance criteria, and any linked PRD or parent issue.
   - If the issue is ambiguous or blocked by missing decisions, ask the user before coding.

2. **Prepare Branch**
   - Check `git status` and current branch.
   - If on `main` or `master`, create a descriptive branch: `git checkout -b feat/issue-<number>-<short-slug>` (or `fix/...`).

3. **Implement & Test**
   - Locate relevant files in the codebase.
   - Follow the `tdd` skill where applicable: write or update tests for the acceptance criteria first, then implement the minimal code to pass.
   - Run the project's test suite, linter, and build/typecheck commands to verify everything passes.

4. **Code Review & Fix**
   - Optionally simplify your diff using the `simplify-changes` skill.
   - Run the `code-review` skill on your local changes/branch before committing.
   - Present all findings/issues from the review to the user and ask which ones they want fixed.
   - Apply the requested fixes and re-verify tests/checks.

5. **Deliver**
   - Ask for the user's explicit approval before proceeding to commit and open the PR.
   - Once approved, use the `commit-push-pr` skill (or `gh pr create --draft`) and include `Closes #<number>` in the PR body.
