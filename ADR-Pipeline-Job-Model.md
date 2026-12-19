---
status: accepted
decided: 2026-10-07
amended: 2026-12-19
decision: "Prep as an additive container; one job delivers one deliverable, as checkpointed steps; all jobs planned up front, a chosen subset executed"
related_issues: [56, 41]
---

# ADR: Pipeline Job Model

**Status:** Accepted (amended 2026-12-19: job granularity, steps, up-front planning)
**Related:** [[Architecture]] · GitHub #56 (runtime-agnostic pipeline) · #41 (resilient upload)

---

## Context

- The pipeline must run from the browser (worker), a backend, or a CLI.
- Users, and later sponsors with their own API key, trigger only the steps they need, and can enrich a prep repeatedly: 5 questions now, 5 more later, cheat sheets or podcasts after that.
- Current storage doesn't allow this: one run per prep, concepts and tasks as JSON, outputs copied to the real tables only at the end, cost tied to an entity that may not exist, authorization baked into repository functions.
- Amendment: jobs were cut by agent (OCR, extract, merge, meta, asset each their own), so no single job delivered something a user can see. A batch ("100 preps, then run 700 of the 1000 question jobs") could not be planned, budgeted or reported per deliverable.

## Decision

1. **Prep is a container; a job is an additive enricher.** No pipeline "run". Job types: `page` and `question`; later others. A new type needs no core change.
   - `page`: the prep's unprocessed images in; pages, concepts new to the prep, title and metadata out.
   - `question`: a finished question out, including its asset when the hint needs one.
2. **Creation is separate from execution.** A job is created with its resolved config (never the API key) and its input ids. Anyone allowed can execute it later, in any runtime.
3. **Statuses: `created → executed | failed(reason)`.** No leases, no polling. Commit is one transaction: write outputs and flip status with a conditional update. If two executors race, the loser's output is discarded — wasted spend, never duplicates.
4. **Every failure is retriable; there is no fatal class.** The attempt cap only stops automatic resume; an explicit retry resets it and reuses finished steps. Force-retry clears the steps first and re-flags their calls as wasted. A `question` job whose review loop is exhausted fails like any other; its retry redraws the concept mix, since an unsuitable mix is the likeliest cause.
5. **A job is one deliverable made of checkpointed steps.** A step's output and its LLM calls are persisted when it completes; a rerun skips finished steps. A step commit is conditional per key (first writer wins), so concurrent runners can't both commit a step.
   - `page`: OCR and extract per image with bounded parallelism, merge per image in upload order, then meta. If some images fail, the job fails and a retry reruns only those.
   - `question`: concept mix, build → review → rewrite, asset (only if needed).
   - Concept merging sits behind an interface, so the canonical concept resolver replaces it without touching the job.
6. **Dependencies are existing entities only; planning is up front per stage.** A job is created only when the entities it reads exist: the `page` job first, all `question` jobs once concepts exist. Planning creates every job of a stage as `created` and returns the ids; no LLM calls. Running takes chosen ids or a count; a budget is derived from the cost estimate over those ids. No job-to-job graph; job inputs are a join table, so the dependency graph stays queryable.
7. **The planner draws the initial concept mix**, so a batch stays balanced across concepts. The job redraws only on retry. On commit, the job's concept inputs are the mix actually used.
8. **Jobs write straight into target tables** — Page, Concept, Question, Asset — each carrying `producedByJobId`. No staging, no copy step.
9. **Cost lives on the job, attributed per step.** One generation-meta row per LLM call, labelled with its step and a wasted flag, linked to the job.
   - A checkpointed step's calls count as useful while the checkpoint stands; dropping it or losing a save race flags them wasted.
   - An entity's own cost: entity → job → meta. Dependency cost: transitive walk over job inputs, shown as "incl. upstream" (not summable across cards).
   - Prep total: sum over jobs. A run estimate prices the observed mean tokens per step at each job's own model; it makes no LLM calls and refuses to guess for a step never observed.
10. **Retention.** Executed jobs, their steps and meta are kept for the life of the prep and cascade on prep delete. No pruning.
11. **Ports.** Core is pure TS: `Store`, `Llm` (OpenAI-compatible, so local models work), `ProgressSink`, `AbortSignal`; takes one fully resolved config. Adapters: server DB store, API-client store for the browser, file store for the CLI.
12. **Actor vs owner.** Jobs record who created and who executed them. Initially owner-only; sponsors later. The Store contract carries the actor from the start.

## Consequences

- Upload pages become the Page entity; its status is transitional and derives from the `page` job.
- Per-job resume: a crash or failure costs at most the step in flight (inside a `question`, the build/review loop restarts).
- A rejected page is no longer costed separately; its wasted calls show on the `page` job.
- Pre-release, existing preps with the old per-agent job types were deleted, not migrated.
- Out of scope: leases, pruning, sponsor permissions, the browser-worker runner.
