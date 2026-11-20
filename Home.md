# forge-harness (FH)

**FH is a meta-harness for [Claude Code](https://github.com/anthropics/claude-code): it helps you build harnesses and skills — the rules, gates and memory a project needs — and checks them before they ship.**

A *harness* is what you wrap around an AI agent in one project so it stops needing the same instructions every session: rules it follows, checks that block bad changes, and a record of what it learned. A *meta*-harness is the one that builds and verifies those, project after project.

## Who it is for

People who use Claude Code (or another coding agent) on real projects and are tired of repeating themselves, or of finding out too late that a change was wrong.

## Start in 30 seconds

Pick one door.

**Just the gate** (no clone, no plugin, no Claude Code session; needs Node and a logged-in `claude` or `codex` CLI):

```bash
cd your-repo && npx --package @chrono-meta/fh-gate fh-gate
```

It reviews the `git diff` of the current repo and prints a typed verdict: `PASS | PENDING | BLOCKED | ESCALATE`.

**The whole harness, inside Claude Code:**

```bash
claude plugin marketplace add https://github.com/chrono-meta/forge-harness.git
claude plugin install -s user fh-meta@forge-harness
git clone https://github.com/chrono-meta/forge-harness.git ~/projects/forge-harness
cd ~/projects/forge-harness && claude          # then type: hi
```

FH greets you with a short menu: create your first project, map an existing one, or read the guide. Full steps, requirements and what each door gives you: the [README](https://github.com/chrono-meta/forge-harness#quick-start).

## What you get

| You get | In practice |
|---|---|
| **A gate before merge** | A diff is judged before it lands and the verdict names what the change lost. It works on your own code, not only an agent's. |
| **Memory that carries over** | `tracks/` keeps what each session learned, so session 2 starts where session 1 stopped. (Design intent; no measured benefit is published.) |
| **Someone who picks the check for you** | Say "diagnose this project" and get a ranked list of what to fix. Nothing changes until you approve each item. |

What it cannot do is stated on the same page: [What it can and cannot do](https://github.com/chrono-meta/forge-harness#what-it-can-and-cannot-do).

## Read more

| If you want… | Go to |
|---|---|
| A first session, step by step (Korean) | [`docs/USER_GUIDE.md`](https://github.com/chrono-meta/forge-harness/blob/main/docs/USER_GUIDE.md) |
| Commands and trigger phrases | [`CHEATSHEET.md`](https://github.com/chrono-meta/forge-harness/blob/main/CHEATSHEET.md) |
| Which model tier gives what | [`docs/model_tier_expectations.md`](https://github.com/chrono-meta/forge-harness/blob/main/docs/model_tier_expectations.md) |
| The whole picture, every node a real path | [`docs/map/FH_MAP.md`](https://github.com/chrono-meta/forge-harness/blob/main/docs/map/FH_MAP.md) · [interactive map](https://chrono-meta.github.io/forge-harness/) |
| Maturity grades and why each holds | [`ship_readiness_gate.md`](https://github.com/chrono-meta/forge-harness/blob/main/knowledge/shared/harness-core/ship_readiness_gate.md) |
| Why it exists, what it believes | [`docs/WHY.md`](https://github.com/chrono-meta/forge-harness/blob/main/docs/WHY.md) · [`docs/ETHOS.md`](https://github.com/chrono-meta/forge-harness/blob/main/docs/ETHOS.md) |
| Contribute | [`docs/CONTRIBUTING.md`](https://github.com/chrono-meta/forge-harness/blob/main/docs/CONTRIBUTING.md) |

## Wiki pages

| Page | What it is |
|---|---|
| [FH gates and Claude Code auto mode](Gate-vs-Claude-Code-Auto-Mode) | Where the two overlap, where they differ, and why they are stacked rather than chosen between |
| [When a check cannot measure, it must say so](Absence-Renders-As-Pass) | A failure pattern seen six times in one day: a check that could not measure something reported it as a pass, and how to fix that |
| [Measured effects](Measured-Effects) | What was measured with a rule sealed in advance and came out ahead — and how many results did not, counted on the same page |

The repository is the canon (rules, gates, grades). This wiki keeps only write-ups that make sense on their own.
