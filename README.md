# UIID skills

Claude Code plugins for working with Linear projects and pull requests. They started in the [UIID design system](https://github.com/uiid-systems/design-system) and are being made to work in any repo that uses Linear and GitHub.

## Plugins

| Plugin | What it does                                                                                                                                                                  |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `uiid` | Graphs a Linear project's tickets in dependency order, builds one ticket, a milestone or a whole project with one draft PR per ticket, and reviews and triages pull requests. |

## Install

Install the latest release in Claude Code:

```
/plugin install uiid --marketplace uiid-systems/skills
```

### Pin a version

Pin the marketplace to a release tag, and every plugin in it resolves from that tag:

```
claude plugin marketplace add uiid-systems/skills#v0.1.0 --scope project
claude plugin install uiid@uiid-skills --scope project
```

That records the pin in the repo's `.claude/settings.json`, which a team can commit:

```json
{
  "extraKnownMarketplaces": {
    "uiid-skills": {
      "source": {
        "source": "github",
        "repo": "uiid-systems/skills",
        "ref": "v0.1.0"
      }
    }
  },
  "enabledPlugins": {
    "uiid@uiid-skills": true
  }
}
```

`ref` takes a tag, a branch or a full commit SHA. Use a SHA when the pin must never move.

### Update

Change `ref` to the new tag, then run:

```
claude plugin marketplace update uiid-skills
claude plugin update uiid@uiid-skills
```

Run `/reload-plugins` in any open session. Releases and their changelogs are on the [releases page](https://github.com/uiid-systems/skills/releases).

## Build tickets

Three skills build from Linear, one for each size of job:

```
/uiid:build-ticket ENG-123
/uiid:build-milestone P-ENG-4 M-2
/uiid:build-project P-ENG-4
```

- `uiid:build-ticket` takes one ticket: an agent builds it test first in its own worktree, reviewers check it until it passes, and it opens as a draft pull request.
- `uiid:build-milestone` does that in parallel for every ready ticket in one milestone, then says what the milestone still needs. `M-2` is the milestone whose name is numbered 2, such as `2. Checkout`, or the second in the project when no name has a number. The skill asks before it builds in that second case.
- `uiid:build-project` does the same for every ready ticket in the project.

They need no setup file. They read how to install, check and commit from the repo's `AGENTS.md`, `CLAUDE.md`, scripts and CI, and open every result as a draft pull request. Nothing merges until you take it out of draft.

A draft still runs CI, and a build may change workflow files. Make sure your CI gives draft pull requests only the secrets and permissions you are comfortable with.

## Requirements

- Claude Code
- The Linear MCP connector and the `gh` CLI
- Optional: the `gh stack` extension, which lets a milestone or project run build a ticket on top of one from the same run. Without it, that ticket waits until the first pull request merges.

## License

MIT. The reviewer files in `uiid:review-pr` and `builder.md` in `uiid:build-ticket` are adapted from [agent-skills](https://github.com/addyosmani/agent-skills) by Addy Osmani, also MIT.
