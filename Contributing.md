# Contributing

How work gets proposed, built, and shipped — for me and for anyone else touching this public repo. See [[Vision]] for why; this page is about process, not direction.

## The aspiration

A mostly-automated delivery loop where my role is **approving tickets and approving PRs**, not writing code day to day: a draft idea gets refined and estimated by an agent, a coding agent picks up ready work and opens a PR against dev, a reviewer agent reviews it and allows one automatic fix round, and I do the final check and merge. Dev and prod are separate environments; prod only moves forward once dev has proven a change out. Quality gates (tests, linting, type-checking) stay non-agentic so agents are held to the same bar as anyone else.

This automation is tooling, not a product feature — it isn't tracked as an epic, and it evolves in parallel with product work.

## Trust boundary for a public repo

Anyone can open an issue or a PR here, which means issue text is untrusted input the moment it isn't mine. Refinement and estimation agents don't run automatically on everything:

- **Issues I write** enter the refinement pipeline automatically — I trust my own input.
- **Issues opened by anyone else** sit untouched until I've looked at them. Nothing auto-refines, auto-estimates, or auto-labels them. If I want to pursue one, I bring it into the pipeline myself (relabel it or rewrite it as my own).
- **External PRs** get the same reviewer-agent pass as agent-authored ones, but merge is always mine regardless of who or what opened it.

The point isn't distrust of contributors — it's that an unreviewed agent pipeline running on arbitrary public text is a real surface (spam, prompt injection aimed at the agent, wasted tokens on low-effort input), and a human gate before automation touches it closes that off cheaply.

## Issue types

Every issue is one of four types (a `type:*` label, template at `.github/ISSUE_TEMPLATE/`): **spike** (research/decision, no code deliverable — output is a write-up or ADR), **bug** (something is broken), **coding-task** (pure implementation work), **epic** (a raw idea or theme, not yet broken into tickets). The type decides which template shape an issue gets refined into. Epics skip the estimate phase — sizing intent before it's scoped into sub-issues doesn't mean anything — and go straight from `refined` to `ready`.

## Status pipeline

State tracking is deliberately thin. The **issue `status:*` label** answers one question — *does a human need to act?* — and nothing finer. Everything about *where a PR is* (approved, changes requested, checks red) is read from **GitHub's own native PR state**, not mirrored into labels. The only PR labels are `pr:coding` / `pr:in-review`, which mark **which agent is currently working the PR** — a hint for humans and for future agents in the loop, not a state machine.

### Refinement (issue-pipeline)

`needs-refinement` → **refine** agent → `refined` → **estimate** agent → `estimated` (+ a `size:*` label) → owner reviews → `ready`

Either phase can bail out to `needs-attention` instead of advancing — on a run failure, or when the agent needs an answer from the owner before it can safely continue (it comments with a specific question rather than guessing). Skipping straight to `refined` (bypassing the refine phase) is fine for issues that are already refined by hand — the estimate phase alone still runs.

### Implementation and review (code-pipeline)

From `ready`, the issue moves to `in-progress` and **stays there for the entire active run** — coding, review, the fix round, and an approved-but-not-yet-merged PR all sit under it. It leaves `in-progress` only by being **closed on merge**, or by going to `needs-attention` when a human is needed.

| Issue `status:*` | Meaning |
|---|---|
| `ready` | owner-approved, pipeline may pick it up |
| `in-progress` | pipeline owns it (incl. an approved PR awaiting merge) — no human action needed |
| `needs-attention` | pipeline stopped — failure, unanswered question, round cap, or red checks |

| PR `pr:*` | Meaning |
|---|---|
| `pr:coding` | coder agent is working the PR (a fix round) |
| `pr:in-review` | reviewer agent is working the PR (including waiting for checks) |
| *(no `pr:*` label)* | no agent active — ball is with a human: mergeable, `needs-attention`, or checks still running |

An approved PR is found the normal GitHub way — `gh pr list --search "review:approved"`, or the checks/review column in the PR list. Red checks are red checks. None of that is duplicated into a label.

### The loop

```mermaid
stateDiagram-v2
    [*] --> ready
    ready --> in_progress: coder picks up

    state in_progress {
        [*] --> coding: (no PR yet)
        coding --> in_review: PR opened / fix pushed
        in_review --> coding: reviewer REQUEST_CHANGES (1st) → fix round
        in_review --> pr_approved: reviewer APPROVE
    }

    in_progress --> [*]: owner merges the approved PR (issue closes)
    in_progress --> needs_attention: red test/build check
    in_progress --> needs_attention: 2nd REQUEST_CHANGES (round cap)
    in_progress --> needs_attention: agent crash / no PR / no verdict

    needs_attention --> coding: human re-dispatches
    note right of needs_attention
        Coder runs tests before pushing, so a red
        check is unexpected — it goes straight to a
        human rather than looping back to the coder.
    end note
```

The fix loop is deliberately shallow: the reviewer gets a single automatic fix round for a `REQUEST_CHANGES` verdict. A second rejection escalates to `needs-attention` rather than looping again — a bet that a second failed pass is better spent on a person. A fix round that *crashes* (rather than being rejected) leaves the run in a re-runnable state and doesn't consume that round.

Test and build are gated non-agentically: the `test` and `build` CI checks are the single source of truth for "is it green". The reviewer waits for both and never runs them itself; a red check sends the issue to `needs-attention` with no coder retry, because the coder already runs tests before pushing.

Every transition here is set by the workflow from actual GitHub state (which PR exists, which checks passed, what verdict was submitted), never by an agent following an instruction.

### Tuning the agent jobs

Each agent job (refiner, estimator, coder, reviewer) reads its execution limits — model, max turns, wall-clock timeout, output-token ceiling, and a non-blocking cost-warning threshold — from a single checked-in config file (`.github/agent-pipeline.yml`), with a `defaults` block and per-agent overrides. This keeps every knob visible and adjustable in one place instead of scattered across workflow YAML. The file is schema-validated in CI; an invalid file fails the job like any other error and the standard failure comment points at the run. When the pipeline is consumed as a reusable App, this file is the installer repo's override layer over the App's abstract defaults.

## Commit and PR conventions

PRs are squash-merged, so the PR title becomes the commit on main — write it as a [Conventional Commit](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `refactor:`, etc.). This isn't just a style preference: the release process reads commit history on main to decide the next version bump and to write the changelog, so an unconventional title becomes an unlabeled, invisible change in that history.

Branch names carry the same type prefix as the PR title they'll become: `<type>/<short-slug>`, e.g. `fix/auth-redirect-loop` for a PR titled `fix: ...`. Picking the branch prefix before knowing the PR title (or changing scope mid-branch without renaming) is how these drift apart — worth a second look at branch-creation time and again just before opening the PR.

## Writing PRs and issues

Keep them short and direct — the same conciseness bar as code and docs. Rationale, background, and root-cause analysis live on the issue; the PR says what changed and what to check.

**PR body — three sections, nothing else:**

- **What changed** — bullets, the diff itself
- **Before merging** — checklist of anything the PR depends on: a new Actions variable or secret, a migration to run, a setting to flip. Create it as part of the work and tick the box — don't leave it as a prose instruction for the reviewer.
- **After merging** — checklist of what to verify once it's live

A **Notes** section is for a genuine exception (a known follow-up risk, a deliberate deviation), not a routine part of every PR.

**Issue body** follows its `type:*` template — don't pad it past what the template asks for.

## One PR, one concern

Something out of scope spotted mid-work — dead code, a stale doc, a second bug — gets offered as a follow-up PR or a ticket, not folded into the current branch and not left as a "follow-up:" line in the PR body. A reviewer comment that exposes a real gap (undocumented config, a missing test) gets fixed on the branch, not answered with a reply alone.

## Small changes skip the pipeline

The refine → estimate → ready loop is for work that benefits from being scoped and sized first. It's not a mandatory toll on every change. A small, obvious, self-contained fix — a typo, a wrong constant, a doc correction, a bug with a one-line cause — can go straight to a `fix:` PR with no ticket. The reviewer pass and the owner merge still apply; only the ticket ceremony is skipped.

## Epics and sub-issues

Epics are tracking issues, not specs — they hold intent and scope, not a task list written as text. Only I create epics, or an agent creates one when I explicitly ask for it — never on an agent's own initiative while working an unrelated ticket.

Every issue except bugs is a sub-issue of an epic. A coding-task or spike opened without a parent epic is missing a required link, not a valid standalone ticket — bugs are the one type that can stand alone, since a bug is found, not planned into a theme. When an epic is broken down, each piece becomes its own issue and gets attached as a native GitHub sub-issue of the epic (the "Parent issue" relation), so progress is visible on the epic itself rather than living in a checklist that drifts out of sync.

Blocking dependencies between issues (what can't start before what) use GitHub's native "Blocked by" relation, not a plain-text `#NN` reference in the body. Set it via the web UI, or `gh api graphql` with the `addBlockedBy` mutation (`issueId` + `blockingIssueId`, both GraphQL node IDs) — `gh issue create`/`gh issue edit` have no flag for it. This is a different relation from sub-issues: sub-issue tracks epic membership, "Blocked by" tracks execution order.

## Definition of done

- Every Acceptance Criteria checkbox is checked
- Tests written for the change — placeholder until a real testing strategy exists (#78); once it does, this means whatever that strategy calls for
- All automated checks green (build/test/lint in CI — more of these land as #78 progresses)
- PR merged to main
- For coding-task/bug: the change is verified actually working, not just green in isolation
- For spikes: the decision and its Deliverable are written down somewhere durable (wiki/ADR), not just decided in someone's head

### Verifying "actually working"

The goal: whichever agent implements a ticket does its best to exercise the real change itself — driving a real browser for UI (start the dev server, click through the actual flow, check console/network), making real API calls for backend changes, running real `terraform plan`/`state show` or `gcloud` calls for infra, actually running a migration against dev and checking the resulting schema — rather than treating green tests/type-checks as proof the feature itself works. Deploying to dev first (not just running locally) is often the most realistic way to verify, especially for anything infra- or environment-dependent.

This is a direction to grow into, not a hard gate yet — the tooling to do this well (agents with browser/API/deploy access on every ticket) isn't fully wired up. Until it is: do as much of the above as the available tooling allows, and say explicitly what wasn't verified and why, rather than silently skipping it or claiming full verification that didn't happen.

## Closing and resolving

State what was actually done or found, and the resulting status, in a comment when closing an issue that didn't close via a normal PR merge — investigated and turned out not reproducible, superseded, decided against, etc. Don't close those silently. If the work produced follow-ups, link them by number — GitHub's sub-issue relation is parent/child only, so a lateral "this investigation led to that follow-up" link stays a plain `#NN` reference in text.
