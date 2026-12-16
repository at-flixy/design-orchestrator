# Design Orchestrator

[По-русски](README.ru.md) · [Routing rules](skills/design-orchestrator/SKILL.md)

A Codex skill that picks design specialists based on what the user wants to do. A public pricing page and the billing screen behind it can use the same components but need different design decisions.

**One lead per deliverable.** A second skill joins when it has a distinct job, such as checking keyboard navigation or testing long names. A request for feedback stays read-only.

## Install

Run this in your project with Node.js and npm available.

```sh
npx skills add at-flixy/design-orchestrator --skill design-orchestrator --agent codex --project
```

For all projects, replace `--project` with `--global`. For a manual install, extract the [skill ZIP](https://github.com/at-flixy/design-orchestrator/releases/download/v1.0.0/design-orchestrator.zip) into `.agents/skills/` in your project. Start a new Codex chat.

This repository contains the router only. It reads the installed skill catalog. If a specialist is missing, it can use another suitable skill or work directly from your project conventions. It does not install other skills or edit your configuration.

## Try it

```text
$design-orchestrator Review the signup form for keyboard access and long
translated labels. Report what breaks at 360px. Do not change any files.
```

With the relevant skills installed, this should select `web-design-guidelines` for keyboard access and `break-ui` for label overflow. The review should distinguish browser observations from issues inferred from code.

### Use it automatically

For a project-wide default, add this line to the project's `AGENTS.md`, keeping existing instructions.

```md
For web and app UI/UX design, prototypes, motion or visual review, start with $design-orchestrator when available unless I specify a different workflow. Skip unrelated tasks.
```

## How it chooses

| Request | Expected lead |
| --- | --- |
| Build a public landing page with creative freedom | `design-taste-frontend` |
| Build a brand-constrained site with server rendering | `frontend-design` |
| Design account settings or a team directory | `interface-design` |
| Let me switch between two interactive layouts | `prototype` |
| Improve hover, press and tooltip behavior | `emil-design-eng` |
| Make a web sheet respond to a swipe during dismissal | `apple-design` |
| Stress-test a list with long names and missing values | `break-ui` |
| Audit focus order in a web form | `web-design-guidelines` |
| Change only the SQL behind the page | Skip design work |

## Optional specialists

Install only the tools you want. For example, to use the two reviewers from the sample prompt, run these commands in the same project.

```sh
npx skills add vercel-labs/agent-skills --skill web-design-guidelines --agent codex --project
npx skills add emilkowalski/skills --skill break-ui --agent codex --project
```

Other sources include [Interface Design](https://github.com/Dammyjay93/interface-design), [Taste Skill](https://github.com/Leonxlnx/taste-skill), [Emil Kowalski’s skills](https://github.com/emilkowalski/skills), [Anthropic Skills](https://github.com/anthropics/skills), [Impeccable](https://github.com/pbakaus/impeccable) and [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill). Review their instructions and dependencies before use.

You may download, install and use Design Orchestrator in your projects. Third-party skills are distributed separately under their own terms.
