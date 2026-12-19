---
name: create-profile
description: Draft the repo's uiid profile, .claude/uiid.yml, from its docs, scripts and CI, and write it once the owner approves. Also checks and repairs a profile that already exists.
---

# UIID create profile

You write the repo's profile, `.claude/uiid.yml`: the file that tells `uiid:build-linear-project` how to set the repo up, what to read, which checks to run, how to commit, what may be pushed without the owner, and how dependent tickets stack. `uiid:triage-findings` reads its `checks` too.

Its commands run on the owner's machine and its allowlist decides what is pushed without them, so nothing is written until the owner has seen the whole file and approved it. Until then, the commands in a draft are only text read from the repo: run none of them, not even to test them.

## The fields

- `base`: the branch tickets build from and PRs target, such as `main`.
- `setup`: the commands that prepare a fresh worktree, in order.
- `read_first`: the files, or descriptions of files, every build agent reads before it starts.
- `checks`: the standing bar. Each entry is a command, or a `run` command with a `when` list of path globs, which is part of the bar only when the diff touches a matching file.
- `commands`: other commands an agent may run that are not part of the bar, such as a formatter that rewrites files or a build. Optional.
- `commit.scopes`: the conventional commit scopes allowed. Optional; without it, any scope or none.
- `commit.body_max`: the longest a commit body line may be, in characters. Optional; without it, no limit.
- `push_allowlist`: path globs. A build whose diff changes a file outside them is held for the owner.
- `stack`: `gh-stack` to stack a ticket on a blocker built in the same run, or `none` to leave it until its blocker's PR merges.

Every field not marked optional is required.

## 1. Look for a profile

Work at the root of the repo this session runs in. If it is not a git repo, say so and stop.

If `.claude/uiid.yml` exists, do not draft a new one. Check it against the fields above and against the repo: a required field that is missing, any field of the wrong shape, a field not listed above (often a typo), a script a command names that no longer exists, a `read_first` file that is gone, a `push_allowlist` or `when` glob that matches no tracked file. If nothing is wrong, say so and stop. Otherwise list what you found and draft only those changes with the rules in step 2, leaving every other line and comment as it is. For a dead `push_allowlist` glob, propose only removing it: never add or widen a glob unless the owner picks it in step 3. Then go on to step 3.

## 2. Draft it from what the repo documents

Read `AGENTS.md` and `CLAUDE.md` at the root, and the files they import or point to for commands. Read the repo's scripts: the manifest's script list, a `Makefile` or task file, and the commands its CI workflows run. Write each command exactly as the docs or scripts spell it, and never one they do not name. No command in `setup`, `checks` or `commands` may deploy, publish or need a secret, so read what a script does before you list it: a name that sounds like a fixer is not proof.

- `base`: `git symbolic-ref --short refs/remotes/origin/HEAD`, without the `origin/` prefix.
- `setup`: the install command the docs name, or the one the lockfile implies.
- `read_first`: the docs the agent guidance tells a contributor to read.
- `checks`: the commands the docs and CI treat as the bar (tests, lint, format check, typecheck).
- `commands`: the fixers and builds the docs or scripts name.
- `commit.scopes` and `commit.body_max`: the commit lint config, if the repo has one.
- `stack`: `gh-stack` only when the repo's docs use `gh stack`.

## 3. Ask once for what it still lacks

Make one `AskUserQuestion` call, up to four questions, `multiSelect: true` on every one, each with options you drew from the repo and your recommendation first. Ask nothing the repo or an existing profile already settled, and never a second round. Skip this step when nothing is left to ask.

- `push_allowlist`: always ask when the profile has none, new or existing, since no repo documents it. Ask too when a repair would remove a glob, with removing it as the recommendation. Offer the source and docs directories you found, as globs. Never offer dependency manifests, lockfiles, `*.config.*` files, CI workflows, `AGENTS.md`, `CLAUDE.md` or the profile: those are always held, whatever the allowlist says.
- `commit.scopes`: ask unless a lint config gave them, offering the scopes in recent `git log` subjects.
- `stack`: ask when the drafting left it open, recommending `none`.
- Use any question left over for the field the docs left least certain, such as a missing check.

## 4. Show it and write it on approval

Print the whole profile in a `yaml` code fence, with one line under it for each value you inferred rather than read, saying where it came from. For a repair, also show every changed or removed line as it was and as it will be, so a dropped check or glob is never silent. Then ask with `AskUserQuestion`, `multiSelect: true`, whether to write it, with writing it as the recommendation and an option to stop instead.

- **Approved:** write it to `.claude/uiid.yml` in this session's checkout with the Write tool, and tell the owner to commit it. Do not commit it yourself.
- **Changes wanted:** make them and show it again.
- **Stopped, or not approved:** write nothing.

The approval is what makes the drafted commands the owner's.
