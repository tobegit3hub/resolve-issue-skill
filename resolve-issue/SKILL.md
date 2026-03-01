---
name: resolve-issue
description: End-to-end development workflow that takes a GitHub/GitLab/Bitbucket issue and drives it all the way to a merged pull request. Covers issue analysis, planning, implementation, testing, PR creation, CI monitoring, review feedback, and merging. Use this skill whenever the user references an issue number or URL and wants it resolved, says things like "fix issue #42", "implement this feature request", "resolve this bug report", pastes a link to an issue tracker, or asks to take an issue from ticket to merged PR. Also trigger when the user says "pick up issue", "work on this ticket", or "close out this issue with a PR".
---

# Resolve Issue

Take a tracked issue and drive it from understanding to merged pull request.

## Mode Selection

Detect the user's preferred mode from how they phrase their request rather than always asking:

- **"Fix #42"**, **"resolve this issue"** → Guided mode (default). Pause at checkpoints after analysis, planning, implementation, and review feedback.
- **"Just take care of #42"**, **"go autonomous"**, **"take this to a merged PR"** → Autonomous mode. Run end-to-end, only stop on failure or genuine ambiguity.

If the intent isn't clear, default to guided. The user can switch at any time — "just do it" (→ autonomous), "wait, let me review" (→ guided).

---

## Phase 0: Pre-flight

Before starting real work, quickly verify the basics are in place. These checks take seconds and prevent frustrating failures mid-workflow:

1. **Git identity** — Run `git config user.email` to check. If not set, ask the user to configure it before proceeding.
2. **Platform CLI** — Detect the platform from the git remote (`git remote get-url origin`). Verify the relevant CLI is authenticated:
   - GitHub: `gh auth status`
   - GitLab: `glab auth status`
   - If no CLI is available, fall back to MCP tools or raw API calls where possible.
3. **Repo write access** — Confirm you can push branches. If you're in a fork, note it and adjust the PR target accordingly.
4. **Project conventions** — Check for CLAUDE.md, CONTRIBUTING.md, .github/PULL_REQUEST_TEMPLATE.md, or similar. Scan recent `git log --oneline -10` and `ls .github/` for patterns. This context shapes everything downstream (branch naming, commit format, PR template, test commands).

Don't belabor this — if everything looks fine, move on silently. Only surface issues to the user.

---

## Phase 1: Issue Analysis

### Fetch the Issue

Detect the platform from the URL or context:

- **GitHub:** Use GitHub MCP tools (`issue_read` to get the issue, then `get_comments` for discussion) or `gh issue view`
- **GitLab:** `glab issue view`
- **Bitbucket:** `bb` CLI or the API
- **Just a number like `#42`:** Infer the platform and repo from the git remote

Retrieve everything: title, body, labels, assignees, comments, and linked issues/PRs. Comments are often where the real context lives — someone may have identified the root cause, suggested an approach, or added reproduction steps that didn't make it into the description.

### Understand the Issue

Classify the work:

| Type | What to look for |
|------|-----------------|
| Bug fix | Reproduction steps, error messages, stack traces, affected versions |
| Feature | Acceptance criteria, mockups, user stories, scope boundaries |
| Improvement | Motivation, constraints, what should and shouldn't change |
| Chore | Dependencies, CI config, docs — usually straightforward |

Then identify: What's expected vs. actual? Which parts of the codebase are involved? Are there constraints or preferences in the issue or comments?

### When the Issue is Vague

Many real issues are terse — sometimes just a title. When this happens, don't ask the user to rewrite the issue. Instead:

1. State what you **do** understand from the title and any available context
2. Ask **specific** questions about the gaps that actually matter for implementation (tech choice, scope, acceptance criteria)
3. If you can make reasonable assumptions, state them and ask for confirmation rather than open-ended questions

**Example:** Issue title is "Add dark mode." Don't ask "Can you tell me more?" Instead: "I'll add a dark mode toggle to the settings page using CSS custom properties, covering all existing components. Should I also handle system preference detection, or just a manual toggle?"

### Checkpoint (Guided Mode)

Present: issue type, your understanding, any questions, and a high-level approach. Wait for confirmation. In autonomous mode, skip unless there are ambiguities that would be risky to guess on.

---

## Phase 2: Planning

### Explore the Codebase

Before writing code, build a mental model of the relevant parts:

- **Find related files** — grep/glob for keywords from the issue, function names, component names
- **Read key files** — understand the architecture, patterns, and conventions
- **Check existing tests** — know what's covered and what testing patterns the project uses
- **Scan recent history** — `git log --oneline -10 <relevant-files>` to understand recent trajectory

For **new features** (creating files/directories that don't exist yet), also consider:
- Where do similar things live in the project? Follow the existing organizational pattern.
- What's the naming convention for new files/directories?
- Are there templates, generators, or scaffolding tools the project uses?

### Design the Approach

Outline:
- Specific changes needed, file by file (for new files, include the directory structure)
- Potential risks or side effects
- Dependencies or ordering constraints
- Test strategy — what to add, what to update, what to verify manually
- If the issue is large, suggest breaking it into smaller PRs

### Checkpoint (Guided Mode)

Present the plan with files to create/modify, change summaries, and test strategy. Wait for approval. In autonomous mode, proceed unless scope is substantially larger than the issue suggested.

---

## Phase 3: Implementation

### Create a Branch

Create a branch from the default branch following the project's naming convention (check CONTRIBUTING.md or recent branches). If no convention is apparent, use: `<type>/<issue-number>-<brief-description>` (e.g., `feature/42-add-csv-export`).

### Write the Code

- Follow existing code style and patterns — match the codebase, don't impose preferences
- Keep changes focused on the issue
- Add or update tests to cover the changes
- Update docs if the change affects public APIs or user-facing behavior

### Test Locally

Run the project's test suite:

- Look for test commands in package.json, Makefile, pyproject.toml, Cargo.toml, etc.
- Run at minimum the tests related to your changes; ideally the full suite
- Run linters/formatters if configured
- **Smoke test the result** — if you built something visible (a UI, a CLI command, a game), try it. Open the file, run the command, verify it works beyond just passing tests. If it's not something you can directly verify (e.g., a server-side change), note what manual testing the user should do.

If tests fail, fix the issues before proceeding.

### Commit

Follow the project's commit conventions (check `git log --oneline -10`). If none apparent, use conventional commits:

```
<type>(<scope>): <description>

<body explaining why, not what>

Fixes #<issue-number>
```

Single commit for small issues. Logical commits for larger work.

### Checkpoint (Guided Mode)

Show: changes summary, test results, any deviations from the plan. In autonomous mode, proceed if tests pass.

---

## Phase 4: Pull Request

### Push and Create PR

Push the branch and create a PR:

- **GitHub:** Use GitHub MCP tools (`create_pull_request`) or `gh pr create`
- **GitLab:** `glab mr create`
- **Bitbucket:** `bb pr create` or API

PR description should:
- Reference the issue (`Fixes #42` / `Closes #42` for auto-close on merge)
- Summarize what changed and why
- Highlight anything reviewers should focus on
- Include test evidence
- Follow the project's PR template if one exists

### Monitor CI

After creating the PR, check CI status:

- **GitHub:** `gh pr checks` or MCP tools (`pull_request_read` with `get_check_runs`)
- **GitLab:** `glab ci status`

If CI fails, distinguish between:
- **Your changes broke it** → fix and push
- **Flaky/pre-existing failure** → note it in the PR, tell the user

Repeat until CI is green.

### Checkpoint (Guided Mode)

Report: PR URL, CI status, review request status.

---

## Phase 5: Review and Merge

### Handle Review Feedback

When reviewers comment:

1. Read all feedback and categorize: required changes, suggestions, questions, nits
2. Address required changes with new commits
3. Respond to comments — explain what changed or respectfully push back if appropriate
4. Push and verify CI passes

### Checkpoint (Guided Mode)

Show: feedback received, how each point was addressed, anything worth pushing back on.

### Merge

Once approved and CI is green:

- Use the project's preferred merge method (check recent merged PRs — squash, merge commit, or rebase)
- If the branch is out of date: update it, verify CI again, then merge
- After merging: verify the issue auto-closed (or close it manually), clean up the branch

---

## Edge Cases

**Vague issue** → Ask targeted questions (see "When the Issue is Vague" above). In autonomous mode, switch to guided — don't guess on ambiguous requirements.

**Missing credentials or access** → Tell the user what's needed and why. Don't work around access restrictions.

**Multi-repo issue** → Focus on the current repo. Explain what's needed elsewhere.

**Merge conflicts** → Resolve them by understanding both sides. Ask the user in guided mode if the conflict is substantial or involves unfamiliar code.

**Stale branch** → Update from base, re-verify CI, then proceed.

**No test suite** → Note this in the PR. Suggest what manual verification the user should do. Don't skip testing silently.
