# skills

Project-level [agent skills](https://skills.sh/) for Claude Code (and other agents that read `.agents/skills/`), plus the repo configuration those skills expect.

- Skill sources live in `.agents/skills/<name>/`; `.claude/skills/<name>` is a relative symlink to each, so Claude Code picks them up.
- `skills-lock.json` pins every skill to a source repo and commit.
- `AGENTS.md` (imported by `CLAUDE.md`) tells agents where issues, triage labels and domain docs live; the details are in `docs/agents/`.

## Getting started

```bash
git clone git@github.com:Bartman0/skills.git
cd skills
npx skills install      # only needed if the symlinks or skill folders are missing
```

Open Claude Code in this directory. Type `/` to see the skills; `/ask-matt` tells you which one fits what you're doing.

Managing skills (always pass `-p` to stay project-level):

| Task | Command |
|---|---|
| Add a skill | `npx skills add mattpocock/skills -p -a claude-code --symlink -s <name>` |
| Update all skills | `npx skills update -p` |
| Remove a skill | `npx skills remove <name>` |
| List installed skills | `npx skills list` |

## How skills are invoked

- **Auto**: the agent loads the skill by itself when your request matches its description. You can also type `/<name>`.
- **Manual**: the skill sets `disable-model-invocation: true`, so it only runs when you type `/<name>`.

## Installed skills

### From [`mattpocock/skills`](https://github.com/mattpocock/skills)

| Skill | Invoked | Use it to |
|---|---|---|
| `setup-matt-pocock-skills` | Manual | Configure the issue tracker, triage labels and domain-doc layout. Already run for this repo. |
| `ask-matt` | Manual | Ask which skill or flow fits your situation. |
| `grill-with-docs` | Manual | Get interviewed hard about a plan or design; records terms in `GLOSSARY.md` and decisions as ADRs. |
| `grilling` | Auto | The interview primitive behind `grill-with-docs`, `triage`, `wayfinder` and `improve-codebase-architecture`. |
| `domain-modeling` | Auto | Sharpen domain terminology, edit `GLOSSARY.md`, record ADRs. |
| `codebase-design` | Auto | Design deep modules: interfaces, seams, testability. |
| `prototype` | Auto | Build a throwaway prototype to settle a state-model, logic or UI question. |
| `research` | Auto | Research a question from primary sources into a cited Markdown file. |
| `to-spec` | Manual | Turn the current conversation into a spec issue on GitHub. |
| `to-tickets` | Manual | Split a spec into tracer-bullet ticket issues with blocking links. |
| `implement` | Manual | Implement one ticket or spec, test-first, ending in a code review. |
| `implement-spec` | Manual | Implement a whole spec's tickets in parallel on one integration branch. |
| `tdd` | Auto | Build a behaviour test-first, red-green-refactor. |
| `code-review` | Auto | Review a branch or PR against the coding standards and the spec. |
| `pr` | Auto | Write a PR description. |
| `retro` | Manual | Run a retrospective on a session and improve the agent's environment. |
| `triage` | Manual | Move incoming issues and PRs through the triage labels into agent-ready briefs. |
| `diagnosing-bugs` | Auto | Debug hard bugs and performance regressions from a reproducible feedback loop. |
| `wayfinder` | Manual | Plan an effort too big for one session as a map of decision tickets. |
| `improve-codebase-architecture` | Manual | Scan for deepening opportunities and get an HTML report. |
| `wizard` | Auto | Generate an interactive bash script for steps only a human can do (credentials, dashboards, cutovers). |

### From [`obra/superpowers`](https://github.com/obra/superpowers)

| Skill | Invoked | Use it to |
|---|---|---|
| `brainstorming` | Auto | Work out what you actually want, and get a design approved, before building anything new. |

`brainstorming` and `grill-with-docs` overlap. In this repo, prefer `/grill-with-docs` when the result should feed `/to-spec`, since it leaves a glossary and ADRs behind.

## Typical flows

### Idea to shipped code

```mermaid
flowchart LR
  G["/grill-with-docs"] --> Q{Needs a runnable answer?}
  Q -- yes --> P["/prototype"] --> B
  Q -- no --> B{Multi-session?}
  B -- no --> I["/implement"]
  B -- yes --> S["/to-spec"] --> T["/to-tickets"] --> I2["/implement per ticket<br/>or /implement-spec"]
  I --> R["/retro"]
  I2 --> R
```

- Keep grilling, `/to-spec` and `/to-tickets` in one session; `/clear` between `/implement` runs.
- `/implement` drives `/tdd` and finishes with `/code-review`; `/pr` writes the PR body.

### Other starting points

| Situation | Start with | Then |
|---|---|---|
| Bug reports or requests you didn't write | `/triage` | `/implement` on issues labelled `ready-for-agent` |
| Something is broken or slow | `/diagnosing-bugs` | `/retro` in the same session |
| Huge, unclear effort | `/wayfinder` | `/to-spec` once the map is clear |
| Spare time for upkeep | `/improve-codebase-architecture` | `/grill-with-docs` on the chosen candidate |

## Repo configuration

| File | What it configures |
|---|---|
| `docs/agents/issue-tracker.md` | GitHub Issues on `Bartman0/skills` via `gh`. External PRs are not triaged (`PRs as a request surface: no`). |
| `docs/agents/triage-labels.md` | Default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. |
| `docs/agents/domain.md` | Single-context layout: `GLOSSARY.md` and `docs/adr/` at the root, created on first use. |

GitHub also has the `wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` and `wayfinder:task` labels.

## Not installed

- `mattpocock/skills`: `handoff`, `grill-me`, `to-questionnaire`, `wait-what`, `teach`, `writing-for-agents`. `/ask-matt` mentions them, but no installed skill depends on them. `/handoff` is the one the idea-to-code flow suggests around prototypes.
- `obra/superpowers`: `writing-plans`. `brainstorming` hands off to it once a design is approved; without it, take the approved design to `/to-spec` or `/implement`.
