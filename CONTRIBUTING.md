# Git Guidelines — Professional Software Development

> A complete reference for branching, committing, pull requests, issue tracking, and collaboration.

---

## Table of Contents

1. [Branching Strategy](#1-branching-strategy)
2. [Should You Create a Branch for Every Issue?](#2-should-you-create-a-branch-for-every-issue)
3. [Commit Guidelines](#3-commit-guidelines)
4. [Commit Message Format](#4-commit-message-format)
5. [When and How to Raise a Pull Request](#5-when-and-how-to-raise-a-pull-request)
6. [Closing GitHub Issues via Branches and PRs](#6-closing-github-issues-via-branches-and-prs)
7. [PR Merge Strategies](#7-pr-merge-strategies)
8. [Code Review Guidelines](#8-code-review-guidelines)
9. [Git Workflow — Day to Day](#9-git-workflow--day-to-day)
10. [Branch Protection Rules](#10-branch-protection-rules)
11. [Handling Conflicts](#11-handling-conflicts)
12. [Tags and Releases](#12-tags-and-releases)
13. [Quick Reference Cheatsheet](#13-quick-reference-cheatsheet)

---

## 1. Branching Strategy

Use the **GitHub Flow** model for most teams (simple, effective). Use **Git Flow** only for products with versioned releases.

### Core Branches

| Branch | Purpose | Direct push allowed? |
|---|---|---|
| `main` | Production-ready code at all times | ❌ Never |
| `develop` *(optional)* | Integration branch for features before release | ❌ Only via PR |

### Supporting Branch Types

| Type | Naming Pattern | Example |
|---|---|---|
| Feature | `feature/<issue-id>-short-description` | `feature/42-user-authentication` |
| Bug fix | `fix/<issue-id>-short-description` | `fix/87-login-crash-on-ios` |
| Hotfix | `hotfix/<issue-id>-short-description` | `hotfix/101-payment-null-pointer` |
| Chore / Infra | `chore/<short-description>` | `chore/upgrade-node-18` |
| Docs | `docs/<short-description>` | `docs/update-api-readme` |
| Release | `release/<version>` | `release/2.4.0` |
| Experiment | `experiment/<short-description>` | `experiment/gpt4-integration-spike` |

### Rules

- Branch names must be **lowercase and hyphenated** — no spaces, no camelCase
- Always include the **issue ID** when a GitHub issue exists
- Keep branch names **short but descriptive** — a reader should know the purpose at a glance
- Delete branches **immediately after merging** — stale branches are noise

---

## 2. Should You Create a Branch for Every Issue?

**Yes. Always. No exceptions.**

Each issue represents one unit of work. Each branch represents one unit of change. Keeping them 1:1 gives you:

- **Isolation** — changes don't bleed into unrelated work
- **Clean PRs** — reviewers see exactly what changed for exactly one reason
- **Easy rollback** — you can revert one feature without touching others
- **Traceability** — the full history of any decision is preserved

### What counts as "one issue"?

| Scope | One branch? |
|---|---|
| Add a new feature | ✅ Yes |
| Fix a single bug | ✅ Yes |
| Refactor one module | ✅ Yes |
| Update multiple unrelated configs | ❌ Split into separate issues + branches |
| Fix 3 bugs at once | ❌ Three branches, three PRs |

### Creating a branch from an issue

On GitHub, open the issue and click **"Create a branch"** from the right sidebar. This automatically links the branch to the issue. Or manually:

```bash
git checkout main
git pull origin main
git checkout -b feature/42-user-authentication
```

---

## 3. Commit Guidelines

### The Atomic Commit Principle

> One commit = one logical reason for change.

Ask yourself: *"Can I describe this commit without using the word 'and'?"*

- ✅ `fix: prevent null crash when user session expires`
- ❌ `fix crash, update styles, and clean up old imports`

### When to commit

| Situation | Action |
|---|---|
| One logical unit of work is complete and stable | ✅ Commit now |
| Multiple files changed for the same reason | ✅ One commit |
| Same file changed for two different reasons | ✅ Use `git add -p` to split |
| Feature is half-done and broken | ⏳ Wait or use a `wip:` commit on feature branch only |
| You're about to switch context | ✅ Commit or stash |

### Staging selectively with `git add -p`

Use patch mode to stage only what belongs in the current commit:

```bash
git add -p filename.js
```

| Key | Action |
|---|---|
| `y` | Stage this hunk |
| `n` | Skip this hunk |
| `s` | Split into smaller hunks |
| `e` | Manually edit which lines to stage |
| `q` | Quit |

Always review what you're about to commit:

```bash
git diff --staged
```

---

## 4. Commit Message Format

Follow the **Conventional Commits** standard.

### Structure

```
<type>(<optional scope>): <short summary>

<optional body — explain WHY, not WHAT>

<optional footer — issue refs, breaking changes>
```

### Rules for the summary line

- Use **present tense imperative**: `"add"` not `"added"` or `"adds"`
- **50 characters max** — think of it as a newspaper headline
- **No period** at the end
- **Lowercase** after the colon

### Types

| Type | When to use |
|---|---|
| `feat` | A new feature visible to users |
| `fix` | A bug fix |
| `refactor` | Code restructure with no behavior change |
| `perf` | Performance improvement |
| `test` | Adding or fixing tests |
| `docs` | Documentation only |
| `style` | Formatting, whitespace — no logic change |
| `chore` | Build tools, dependencies, config files |
| `ci` | CI/CD pipeline changes |
| `revert` | Reverting a previous commit |
| `wip` | Work in progress — feature branch only, never on main |

### Examples

**Simple fix:**
```
fix(auth): normalize email to lowercase before lookup
```

**Feature with body:**
```
feat(payments): add retry logic for failed Stripe charges

Stripe occasionally returns transient 502 errors during peak load.
Added exponential backoff with a max of 3 retries to handle these
gracefully without triggering duplicate charges.

Closes #134
```

**Breaking change:**
```
feat(api)!: rename /user/profile endpoint to /user/me

BREAKING CHANGE: Clients using /user/profile must update to /user/me.
Old endpoint will return 410 Gone after v3.0.0.

Closes #201
```

**Chore:**
```
chore: upgrade eslint from v7 to v8
```

### What NOT to do

```
# Too vague
fix bug
update stuff
changes
wip
final
final v2
ok now it works

# Describes WHAT not WHY (the diff already shows what)
add .toLowerCase() to email field
rename usr to user in auth.js
```

---

## 5. When and How to Raise a Pull Request

### When to open a PR

Open a PR when:

- ✅ The feature or fix is **complete and working**
- ✅ All **existing tests pass** locally
- ✅ You've added **tests for new behavior**
- ✅ The code is **self-reviewed** — read your own diff first
- ✅ The branch is **up to date** with `main`

Use a **Draft PR** when:

- You want early feedback before it's ready
- You're blocked and want visibility
- It's a large change and you want iterative review

```bash
# Update your branch before opening PR
git fetch origin
git rebase origin/main

# Or merge main into your branch
git merge origin/main
```

### Anatomy of a good PR

```markdown
## What does this PR do?
Adds email normalization to the login flow to prevent case-sensitive 
login failures reported in issue #87.

## Why?
Users were unable to log in if they registered with uppercase letters
in their email. Our auth comparison was case-sensitive.

## How was it tested?
- Unit test added: `auth.test.js` — covers lowercase, uppercase, mixed case
- Manually tested on staging with 3 test accounts

## Screenshots (if UI change)
[before/after screenshots here]

## Checklist
- [x] Tests added
- [x] No console.log statements left
- [x] Branch is up to date with main
- [x] Self-reviewed the diff

Closes #87
```

### PR size guidelines

| PR Size | Lines changed | Verdict |
|---|---|---|
| Ideal | < 400 lines | Easy to review thoroughly |
| Acceptable | 400–800 lines | Reviewers may need extra time |
| Too large | > 800 lines | Split into smaller PRs |

> Large PRs get rubber-stamped. Small PRs get real reviews.

### Requesting reviewers

- Assign **1–2 reviewers** — more than 2 dilutes accountability
- Tag domain experts if the change touches unfamiliar territory
- Don't assign reviewers to Draft PRs unless asking for specific input

---

## 6. Closing GitHub Issues via Branches and PRs

GitHub can **automatically close issues** when a PR is merged by using keywords in the PR description or commit message.

### Closing keywords

Place these in the PR description or the last commit message:

```
Closes #42
Fixes #42
Resolves #42
```

- These are **case-insensitive**: `closes`, `Closes`, `CLOSES` all work
- Works with multiple issues: `Closes #42, Closes #87`
- The issue closes **only when the PR merges to the default branch** (usually `main`)

### Where to put closing references

**In the PR description** *(recommended)*:
```markdown
## Summary
Adds password reset flow for users who forgot credentials.

Closes #55
```

**In the final commit message**:
```
feat(auth): add password reset via email token

Users can now request a password reset link sent to their registered
email. Token expires in 1 hour.

Closes #55
```

### Linking without auto-closing

If you want to reference an issue without closing it:
```
Related to #42
See #87
Part of #100
```

### Branch → Issue traceability

When you name your branch `feature/42-user-authentication`, GitHub automatically links the branch to issue #42 in the UI — making it visible which issue is actively being worked on and by whom.

---

## 7. PR Merge Strategies

Choose the right strategy based on your team's history philosophy.

---

### Squash & Merge *(recommended for most teams)*

All commits from the branch are combined into **one single commit** on `main`.

```
feature branch:  A --- B --- C --- D (WIP, fix, oops, done)
                                    ↓ squash
main:            ... --- X --- S    (S = all of A+B+C+D as one clean commit)
```

**Use when:**
- Feature branches have messy WIP commits
- You want one commit per feature in `main`'s history
- The team values clean, readable top-level history

**Commit message:** Write a high-quality summary when squashing — the individual messages are gone.

**Revert:** One `git revert <S>` undoes the entire feature.

---

### Rebase & Merge

All commits from the branch are **replayed on top of main** as new commits. Linear history, no merge commit, individual commits preserved.

```
feature branch:  A --- B --- C
                              ↓ rebase
main:            ... --- X --- A' --- B' --- C'
```

**Use when:**
- Individual commits are high quality and worth preserving
- The team values granular, linear history
- Commits represent logical, independently meaningful steps

**Warning:** Never rebase shared branches — it rewrites history and breaks others' local copies.

---

### Merge Commit (`--no-ff`)

Creates a **merge commit with two parents**, preserving the full branching structure.

```
feature branch:  A --- B --- C
                              \
main:            ... --- X --- M   (M has two parents: X and C)
```

**Use when:**
- Open source projects where contributor history matters
- Auditing and compliance require full historical fidelity
- You want to clearly see when a feature branch was integrated

---

### Decision Guide

```
Does the feature branch have clean, meaningful commits?
├── Yes → Rebase & Merge (preserve all commits, linear history)
└── No (WIP, fixup, messy) →
        Is this an open source project?
        ├── Yes → Merge Commit (preserve contributor history)
        └── No  → Squash & Merge (one clean commit per feature)
```

---

### Enforcing a strategy in GitHub

In **Settings → General → Pull Requests**, disable the strategies you don't want. This prevents inconsistency across the team.

---

## 8. Code Review Guidelines

### For the author

- **Self-review first** — read your own diff in GitHub before requesting review
- **Keep PRs small** — under 400 lines whenever possible
- **Respond to all comments** — even if just "done" or "good point, left as-is because..."
- **Don't take feedback personally** — the reviewer is critiquing code, not you

### For the reviewer

Use a tiered comment system to signal urgency:

| Prefix | Meaning | Blocks merge? |
|---|---|---|
| `blocker:` | Bug, security issue, contract violation | ✅ Yes |
| `should:` | Code smell, missing test, design concern | ✅ Usually |
| `nit:` | Minor style/naming preference | ❌ No |
| `q:` | Genuine question — not requesting change | ❌ No |
| `idea:` | Optional suggestion for future consideration | ❌ No |

**Examples:**
```
blocker: This will throw a null pointer if user is not logged in — needs a guard.

should: This function is doing two things — fetching and transforming. Consider splitting.

nit: `data` could be named `userProfiles` for clarity.

q: Why are we using a Set here instead of an Array? Just curious about the reasoning.

idea: Could be interesting to memoize this in the future when the list grows.
```

### Approval standards

- At least **1 approval** required before merge (2 for critical paths)
- Reviewer should **pull and run the code** for complex changes
- Don't approve just to be nice — a rubber stamp is worse than no review

---

## 9. Git Workflow — Day to Day

### Starting new work

```bash
# 1. Always start from an updated main
git checkout main
git pull origin main

# 2. Create your branch (include issue ID)
git checkout -b feature/42-user-authentication

# 3. Work, stage selectively, commit atomically
git add -p
git commit -m "feat(auth): scaffold login form component"

git add -p
git commit -m "feat(auth): connect login form to auth API"

git add -p
git commit -m "test(auth): add unit tests for login validation"
```

### Keeping your branch up to date

```bash
# Rebase onto latest main (preferred — keeps history linear)
git fetch origin
git rebase origin/main

# If conflicts arise during rebase
# Fix conflicts in files, then:
git add <resolved-file>
git rebase --continue

# To abort if things go wrong
git rebase --abort
```

### Before opening a PR

```bash
# 1. Make sure you're up to date
git fetch origin
git rebase origin/main

# 2. Review your own changes
git diff origin/main

# 3. Run tests
npm test  # or your test command

# 4. Push
git push origin feature/42-user-authentication
```

### After PR is merged

```bash
# 1. Switch back to main
git checkout main

# 2. Pull the merged changes
git pull origin main

# 3. Delete the local branch
git branch -d feature/42-user-authentication

# 4. Delete the remote branch (if not auto-deleted by GitHub)
git push origin --delete feature/42-user-authentication
```

---

## 10. Branch Protection Rules

Configure these in **GitHub → Settings → Branches → Add Rule** for `main`:

| Rule | Recommended setting |
|---|---|
| Require PR before merging | ✅ Enable |
| Require approvals | ✅ Minimum 1 (2 for critical repos) |
| Dismiss stale reviews on new commits | ✅ Enable |
| Require status checks to pass | ✅ Enable (CI must be green) |
| Require branches to be up to date | ✅ Enable |
| Restrict who can push to main | ✅ Only repo owners/leads |
| Allow force pushes | ❌ Disable |
| Allow deletions | ❌ Disable |

---

## 11. Handling Conflicts

### During rebase

```bash
# When git rebase hits a conflict, it pauses and tells you which file
# Fix the conflict in your editor (look for <<<<<<, =======, >>>>>>>)

git add <resolved-file>
git rebase --continue

# Repeat for each conflicting commit
```

### During merge

```bash
git merge origin/main

# Fix conflicts in editor
git add <resolved-file>
git commit  # Git generates the merge commit message automatically
```

### Preventing conflicts

- **Rebase frequently** — don't let your branch drift far from `main`
- **Keep PRs small** — fewer lines = fewer opportunities for conflict
- **Communicate** — if two people need to touch the same file, coordinate

---

## 12. Tags and Releases

### Creating a version tag

```bash
# Lightweight tag
git tag v1.4.0

# Annotated tag (preferred — includes message and author)
git tag -a v1.4.0 -m "Release v1.4.0 — adds password reset and dark mode"

# Push tags to remote
git push origin v1.4.0

# Push all tags
git push origin --tags
```

### Semantic Versioning (SemVer)

Use `MAJOR.MINOR.PATCH`:

| Version bump | When |
|---|---|
| `PATCH` (1.0.**1**) | Bug fixes, no new features |
| `MINOR` (1.**1**.0) | New features, backward compatible |
| `MAJOR` (**2**.0.0) | Breaking changes |

### GitHub Releases

After tagging, create a GitHub Release from the tag with:
- A changelog of what changed
- Any migration instructions
- Links to relevant PRs/issues

---

## 13. Quick Reference Cheatsheet

### Branch operations
```bash
git checkout -b feature/42-description     # create and switch to new branch
git branch -d feature/42-description       # delete local branch (after merge)
git push origin --delete feature/42        # delete remote branch
git branch -a                              # list all branches
git fetch --prune                          # remove deleted remote branch refs
```

### Staging and committing
```bash
git add -p                     # interactive patch staging
git diff --staged              # review what's about to be committed
git commit -m "type: message"  # commit with message
git commit --amend             # edit the last commit (before push only)
git stash                      # temporarily save uncommitted changes
git stash pop                  # restore stashed changes
```

### Syncing
```bash
git fetch origin               # download remote changes without applying
git pull origin main           # fetch + merge
git rebase origin/main         # replay your commits on top of latest main
git push --force-with-lease    # safe force push (fails if remote has new commits)
```

### Undoing things
```bash
git restore <file>             # discard unstaged changes to a file
git restore --staged <file>    # unstage a file
git revert <commit-hash>       # create a new commit that undoes a commit (safe)
git reset --soft HEAD~1        # undo last commit, keep changes staged
git reset --hard HEAD~1        # undo last commit, discard changes (destructive)
```

### Inspection
```bash
git log --oneline --graph      # visual branch history
git diff origin/main           # see all changes vs main
git blame <file>               # see who last changed each line
git bisect start               # start binary search for a bug-introducing commit
```

---

## Summary — The 10 Commandments of Professional Git

1. **Never push directly to `main`** — all changes go through PRs
2. **One branch per issue** — always, no exceptions
3. **One commit per logical reason** — atomic commits only
4. **The diff shows WHAT, the message explains WHY** — never waste a message describing the code
5. **Use `git add -p`** — stage with intention, not blindly
6. **Rebase before opening a PR** — keep your branch up to date
7. **Keep PRs small** — under 400 lines, one concern per PR
8. **Use closing keywords** — let GitHub auto-close issues on merge
9. **Delete branches after merge** — keep the repo clean
10. **Never rewrite public history** — no force pushes to shared branches

---

*Following these guidelines ensures your repository's history tells the complete, accurate story of every decision ever made in your codebase — for every teammate, now and in the future.*
