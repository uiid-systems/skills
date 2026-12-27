---
name: build-milestone
description: Build the ready tickets of one milestone in a Linear project in parallel, one draft PR each, and say what the milestone still needs.
argument-hint: "[project and milestone]"
---

# UIID build milestone

You build one milestone of a Linear project. The run is [`uiid:build-project`](../build-project/SKILL.md) held to that milestone's tickets, and each ticket is built by [`uiid:build-ticket`](../build-ticket/SKILL.md). Read both in full, follow `uiid:build-project`, and apply what this file changes.

The argument is a project and one of its milestones, such as `P-ENG-4 M-2`, or the milestone's name in place of its number. With no argument, ask which project and milestone.

## 1. Find the milestone

A milestone is written after its project as `M-` and its number. With no project in front of it, `M-2` is a ticket id if the workspace has a team with the key `M`, so run `uiid:build-ticket` with it; otherwise ask which project is meant before matching. Linear gives milestones no number, so read them with `list_milestones` and find it this way:

- If the milestones' names carry their place in the project, such as `2. Checkout` or `Phase 2`, `M-2` is the one numbered 2. A version, quarter or date in a name, such as `Launch v2`, is not its place.
- If no name carries its place, `M-2` is the second milestone by ascending `sortOrder`. The owner may not know that order, so confirm the milestone with `AskUserQuestion`, `multiSelect: true`, before starting any agent.

If the argument matches none or more than one, or only some names carry their place and none of them is the number asked for, ask the owner which one is meant, listing the project's milestones with their numbers. Never fall back to the whole project.

Say which milestone you matched, by number and name, in the line above the pick list.

## 2. Pick only its tickets

Still read the whole project, calling `get_issue` with relations on every open ticket in it and not only the milestone's, since blockers and gates cross milestones, but pick only tickets whose own milestone is the named one. The rest of the picking rules hold unchanged:

- A ticket in the milestone whose unfinished blocker sits outside it is not ready. Never pull the blocker into the run: list the ticket under `Not this run`, or under its gate's heading if it has one, and name the blocker as the reason.
- A ticket outside the milestone is never picked, asked about or stacked, even when this run frees it.
- Naming a milestone does not open its gate. If a gate stands in front of it, nothing in it is ready until the owner says in this session that the gate has passed.

The list still shows the whole project, with tickets outside the milestone under `Not this run` or their own gate. Cover those with one line for all of them, such as `12 tickets are outside M-2`, instead of a reason each.

## 3. Say where the milestone stands

The closing summary of `uiid:build-project` also says how many of the milestone's tickets are Done, in review, stopped, and not started, and which wait on a ticket outside it.

When every ticket in it that is not Canceled is Done or in review, add what is left before the milestone can close: the draft PRs in the order they should merge, blockers first, and any exit condition its description sets, such as a demo or a check with the owner. List a condition as open unless the owner has said in this session that it is met. Do not mark it met yourself, and never start the next milestone.
