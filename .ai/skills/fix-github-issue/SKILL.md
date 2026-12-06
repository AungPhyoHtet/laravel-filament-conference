---
name: fix-github-issue
description: Review a GitHub issue, solve it, and submit a pull request with the fix. Use when the user asks to fix, resolve, or work on a GitHub issue by number or URL (e.g. "fix issue #12", "/fix-github-issue 12").
argument-hint: "[issue-number-or-url]"
---

# Fix a GitHub issue

Fix GitHub issue `$ARGUMENTS` in this Laravel + Filament application and open a pull request for it. Use the `gh` CLI for every GitHub operation.

## 1. Understand the issue

1. Run `gh issue view $ARGUMENTS --comments` to read the title, body, labels, and discussion.
2. Restate the problem in one or two sentences: what happens now, what should happen instead, and how to reproduce it.
3. If the issue is too vague to act on, or asks for a product decision, stop and ask the user before writing code.

## 2. Investigate

1. Search the codebase for the files involved (Filament resources and pages under `app/Filament`, models, policies, migrations, Livewire components, Blade views).
2. Use Laravel Boost tools where they help: `database-schema` for table structure, `last-error` and `read-log-entries` for exceptions, `browser-logs` for frontend errors, and `search-docs` before relying on any Laravel, Filament, or Livewire API.
3. Find the root cause, not just the symptom. Note any related code that shares the same bug.

## 3. Prepare a branch

1. Check `git status`. If there are uncommitted changes unrelated to this issue, stop and ask the user how to handle them.
2. Update `main` with `git pull`, then create a branch: `git switch -c fix/<issue-number>-<short-slug>`.

## 4. Implement the fix

1. Follow `AGENTS.md`, and read `.ai/rules/index.md` plus every matching rule file before editing, if that directory exists.
2. Activate the relevant project skills for the area you touch (`laravel-best-practices`, `livewire-development`, `tailwindcss-development`).
3. Match the conventions of sibling files. Keep the change as small as the fix allows; do not refactor unrelated code.
4. Do not add dependencies or create new base folders without the user's approval.

## 5. Test

1. Read the `testing-best-practices` skill.
2. Write a Pest test that reproduces the bug (`php artisan make:test --pest <Name> --no-interaction`), confirm it fails before the fix, then passes after it. Pure copy or styling fixes do not need a test.
3. Run the affected tests: `php artisan test --compact <path-or-filter>`.
4. Run `vendor/bin/pint --dirty --format agent` to format changed PHP files.
5. If any test fails, fix it before continuing. Do not open a PR with failing tests.

## 6. Commit and open the pull request

1. Commit with a concise, imperative message in the style of recent commits (`git log --oneline -10`), e.g. `Fix talk submission validation for empty abstracts`.
2. Push the branch: `git push -u origin HEAD`.
3. Open the PR with `gh pr create`:
   - Title: a short summary of the fix.
   - Body: a summary of the root cause, what changed, how it was tested, and `Closes #<issue-number>` so the issue closes on merge.
4. Never merge the PR yourself.

## 7. Report back

Give the user the PR URL, a one-paragraph summary of the root cause and fix, and anything left open (follow-ups, edge cases not covered, questions for reviewers).
