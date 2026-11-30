# Skills map

Each role in [SKILL.md](SKILL.md) is filled by the skill named here. To swap a
skill, change one row. If a skill is not installed, the loop uses its fallback.

**Sources for now:** [obra/superpowers](https://github.com/obra/superpowers),
[github/awesome-copilot](https://github.com/github/awesome-copilot), and one
skill from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills).

| Role | Skill | Source |
| --- | --- | --- |
| plan-interview | `brainstorming` | Superpowers |
| plan | `writing-plans` | Superpowers |
| execute-plan | `subagent-driven-development`/`executing-plans` | Superpowers |
| parallel | `dispatching-parallel-agents` | Superpowers |
| build | `test-driven-development` | Superpowers |
| debug | `systematic-debugging` + Docker helper below | Superpowers |
| comments | `lean-comments` | awesome-copilot |
| simplify | `code-simplification` | Addy Osmani |
| review | `requesting-code-review` via `workbench-reviewer` | Superpowers |
| receive-review | `receiving-code-review` | Superpowers |
| verify | `verification-before-completion` | Superpowers |
| deliver | `workbench-delivery` | workbench |
| follow-ups, tickets | this workbench: [follow-ups.md](follow-ups.md) | workbench |
| pause, resume | this workbench: [handoffs.md](handoffs.md) | workbench |
| reverse-engineer | `reverse-engineer-anything` (optional, consent) | user |
| retro | `retro` (this repo) | workbench |
| retro-council | `retro-council` (optional, explicit request) | workbench |
| ideas | `ideas` (optional review) | workbench |
| spring-clean | `spring-clean` (optional, explicit request) | workbench |

## Phase handoffs

- **Workspace:** Before the first commit or PR, check the task branch and
  isolated worktree against applicable naming preferences. If host-controlled
  names cannot be selected, explain the limitation and agree how to proceed;
  do not move or recreate an existing managed worktree to fix its name.
- **Debug:** for container/native-addon failures, also use `docker-expert`
  (community adaptation). Systematic debugging remains primary.
- **Planning:** `brainstorming` produces the approved design; `writing-plans`
  uses it to produce the implementation plan. Workbench then requests approval
  of that plan and delivery permissions, carrying forward decisions already
  settled rather than restarting the interview.
- **Review:** use `requesting-code-review` to prepare the brief and handle the
  review process. Its reviewer dispatch uses `workbench-reviewer` (or the
  project's own reviewer) instead of `general-purpose`, with the skill's
  template, plan, acceptance criteria, and diff or commit range. This fulfills
  that review step; it is not a second review. Use `receiving-code-review` to
  assess the findings.
- **Design-led UI:** for substantial changes, also follow the independent
  visual verification guidance in [capabilities.md](capabilities.md).

## Install notes

- **Superpowers** installs as a plugin in both Claude Code and VS Code Copilot,
  from `obra/superpowers-marketplace`. Its skills may appear as
  `superpowers:<name>`.
- **`lean-comments` and `code-simplification`** are copied into this repo at
  a pinned commit (see each `NOTICE.md`) and installed with the workbench.
- **`workbench-reviewer`** is this repo's read-only agent (`.agents/agents/`),
  installed for both runtimes. Its name avoids clashing with project agents
  such as a repo's own `reviewer`.
- Install only the mapped `test-driven-development` (Superpowers). Addy's pack
  ships one with the same name; installing the whole pack makes them compete.
