# Fleet Commander

Interactive agent fleet builder for Claude Code. Pick roles, models, and effort levels — then dispatch coordinated agent teams.

## Install

```bash
# Claude Code
/plugin install fleet-commander

# Or add manually to .claude/settings.json
```

## Quick Start

Just ask your agent to deploy a fleet:

> "Deploy 6 agents to refactor the auth module — 2 planners, 2 coders, 2 debuggers"

Or invoke the skill directly for the interactive flow:

> "Use fleet-commander to set up a team"

The skill walks you through 5 quick messages:
1. **Task** — what should the fleet work on?
2. **Roles** — planner, coder, debugger, reviewer, researcher, scout
3. **Counts** — how many of each?
4. **Model + Effort** — two-character codes (e.g., `h1` = Haiku low, `o3` = Opus high)
5. **Confirm** — review and launch

## Roles

| Role | Default | Tools | Focus |
|------|---------|-------|-------|
| planner | h2 | Read, Glob, Grep, Bash | Task decomposition, planning |
| coder | o3 | Read, Edit, Write, Bash, Glob, Grep | Implementation |
| debugger | s2 | Read, Bash, Glob, Grep | Testing, bug investigation |
| reviewer | s3 | Read, Glob, Grep | Code review, quality |
| researcher | h1 | Read, Glob, Grep, WebSearch, WebFetch | Documentation, research |
| scout | h1 | Read, Glob, Grep, Bash | Quick codebase exploration |

Custom roles supported — the skill asks for purpose, permissions, and phase.

## Models + Effort

Two-character shorthand: `<model><effort>`

**Models:** `h` = Haiku, `s` = Sonnet, `o` = Opus
**Effort:** `1` = low, `2` = med, `3` = high, `4` = max

Examples: `h1` (Haiku low), `s3` (Sonnet high), `o4` (Opus max)

Type `y` to accept suggested defaults for all groups.

## Execution Phases

1. **Planners + Researchers + Scouts** — run first, produce context
2. **Coders** — receive plan, implement in parallel
3. **Debuggers + Reviewers** — verify output
4. **Review loop** (optional) — triggered by Critical issues only

## After the Run

Use `fleet-review` to analyze results and get optimized config for next time.

## License

MIT
