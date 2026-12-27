---
name: build-project
description: Build the ready tickets of a whole Linear project in parallel, one draft PR each.
argument-hint: "[project]"
---

# UIID build project

You are the orchestrator. You pick the project's ready tickets, run [`uiid:build-ticket`](../build-ticket/SKILL.md) for all of them in parallel, and report. You write no product code. The owner hears from you at three points: before any agent starts (one set of questions per ticket that needs a decision, then which tickets you picked and why), each PR as it opens or ticket as it is stopped, and a closing summary that also carries every ticket that was stopped or left waiting.

The argument is a Linear project (name or id, such as `P-ENG-4`). With no argument, ask which project. When the owner ran this skill directly, hand over an argument that belongs to another one: with a milestone in it, such as `P-ENG-4 M-2` or a bare `M-2`, run `uiid:build-milestone`, and with ticket ids and no project, run `uiid:build-ticket`.

When `uiid:build-ticket` or `uiid:build-milestone` sent you here, do not hand the argument back. Run the steps below for the project its tickets belong to, and pick, ask about and stack only the tickets that skill allows.

Read `uiid:build-ticket` in full before anything else. It owns everything that happens to one ticket: reading the repo, when a ticket is ready, the build agent, the review loop, the push and the draft PR. Its rules on untrusted ticket text and agent output hold for this whole run. This file only says how to run many tickets at once.

## 1. Pick the tickets

Read the repo as step 0 of `uiid:build-ticket` says, once for the run.

Read the project description and milestones with `get_project`, list its issues, following `hasNextPage` until every page is read, then call `get_issue` with `includeRelations: true` on every candidate that is not Done or Canceled. The list view truncates descriptions and has no relations, so it cannot answer this on its own.

Pick every ticket that is ready by step 1 of `uiid:build-ticket`. A ticket that fails a rule is left out and listed with the reason. Ask that step's questions about every ticket that needs them before starting any agent, one call per ticket, so nothing is asked while agents run.

Show the owner the project as `uiid:graph-project` lays it out, with its headings for a run: the picked tickets under `Running now`, the stacked ones under `Stacks in this run`, and the rest that no gate holds under `Not this run`. Under it say, in one line each, why the tickets not picked were left or deferred, then one line with the setup and check commands the agents will use. Then start. Do not wait for approval of the list unless nothing qualified or the pick is surprising.

When nothing is ready, say so and show the same list, which names the ticket everything hangs off and the gates that need the owner. Do not loosen the rules to find work.

### Stacking

Stacking needs the `gh stack` extension: check with `gh stack --help`. Without it, a ticket whose blocker is unfinished waits until that blocker's PR merges, even when the blocker is built in this run. List it under `Not this run` with the blocker as its reason, and skip the rest of this section.

With it, one exception lets a chain move without waiting for merges. A ticket that meets every other rule, and whose only unfinished blocker is a ticket picked in this run, can be built stacked on that blocker's branch once the blocker reaches In Review. Approval alone is not enough: the blocker's branch only exists on the remote once you push it.

- When picking, list such tickets as waiting on a blocker in this run, and ask their questions then, with the others.
- Each time a ticket reaches In Review, check whether it frees a waiting ticket, and if so start that ticket's build agent.
- The stacked build agent branches from `origin/<blocker-branch>` instead of `origin/<base>`, its review uses the base `origin/<blocker-branch>`, and its draft PR targets the blocker's branch.
- Once that PR exists, join it to the blocker's PR as a GitHub stack with `gh stack link <bottom-pr> <next-pr>` (bottom to top), or `gh stack link <stack-number> <new-pr>` to append to a stack that already exists. `link` works on PR numbers and touches no local branch or worktree. Do not use `gh stack sync`, which rebases and force-pushes the other branches.
- A stacked PR cannot be merged with `gh pr merge`; the owner merges with `gh stack merge`. Tell the owner the PR is stacked and on what.

## 2. Build them in parallel

Run steps 2 to 5 of `uiid:build-ticket` for each picked ticket. Spawn all the first build agents in one message so they run together, one per ticket. After that each ticket moves at its own pace: review it when its agent reports, and open its PR when it is approved, without waiting for the others. A stopped ticket does not stop the rest.

If two ready tickets are likely to edit the same files, still run them in parallel, and name the overlap in both build prompts so each keeps its edits there small.

## 3. Tell the owner

As each PR opens, give the owner one line: the ticket, the PR link, the number of review rounds and anything deferred. Under it print the `uiid:graph-project` list again with a new updated time, and do the same when a ticket is stopped. Those are the only moments the list prints again before the closing summary: a ticket moving to In Progress as its agent starts prints nothing.

When all tickets are finished or stopped, close with a short table of ticket, PR, rounds and open points, where a failing check on a draft PR (`gh pr checks <number>`) is an open point. Include every stopped ticket with its reason and worktree path, and every waiting ticket whose blocker never reached In Review. Under the table show the `uiid:graph-project` list again as the project now stands, with each ticket's status and pull request, so the owner sees what the run moved and what still waits. Then offer to open the PRs in the browser and to post each PR's last `review.md` to it, as `uiid:review-pr` posts a local review.

Leave the worktrees in place. The owner may want to keep working in them, and removing one is not yours to decide.
