# Design — f8 answer says what the run is doing (#33)

`f8 answer` to a run with no open question today prints `run <id> isn't waiting for an answer` whatever the run's situation, and the engineer opens the Temporal UI to tell the cases apart. The maintainer chose "both" (issue comment 7305379083): describe the run to tell ended and nonexistent apart, and show the stage from its `state` query when it has one. The message comes from a pure function in `run.ts` (`notWaiting`), fed by `main.ts`: the query first, then — only when no question is open — one describe. The exit code stays 1 and nothing is signalled, as the issue pins.

## Acceptance rows

| Behaviour | Test |
| --- | --- |
| A run that moved on (its answer came from Collie or another `f8 answer`) prints its current stage: `run k3x9qa is on review-1, not waiting` | `an answer to a run that isn't waiting says what it's doing` (new, `cli/test/run.test.ts`) |
| A run between steps, or still working before its question, prints its stage the same way | same test |
| A running run with no `state` to show — an SDLC run, or a flow in the instant before its first step (`stage` still empty) — prints `run k3x9qa is running, not waiting` | same test |
| A run that ended prints `run k3x9qa ended (completed)` / `(failed)` / `(terminated)` — describe's status name, lowercased, underscores as spaces | same test |
| A run that doesn't exist prints `no run k3x9qa` | same test |
| The exit code stays 1 and nothing is signalled: the describe path only prints, and the signal still fires only past the question check | not unit-testable — `main.ts` connects to Temporal at module top level and the repo leaves it untested; the branch keeps its shape, verified in review |
| A waiting run is answered exactly as before | unchanged path; the spec's Answer scenario |

## Done when

- Every acceptance row passes.
- `npm test` and `npm run typecheck` pass.

## Files that change

- `cli/src/run.ts` — `notWaiting(run, stage, status)`, the message for an answer with no question. `stage` is the run's `state.stage` (undefined when the run has no `state` or its stage is empty), `status` is describe's status name (undefined when the describe fails): no status → `no run <run>`; a status other than `RUNNING` → `run <run> ended (<status lowercased, underscores as spaces>)`; else the stage when there is one, `run <run> is running, not waiting` when not.
- `cli/src/main.ts` — the answer branch: one `getHandle` for query and signal, and with no question open `describe()` it (`.then(i => i.status.name).catch(() => undefined)`) and print `notWaiting(args.run, s?.stage || undefined, name)`.
- `cli/test/run.test.ts` — the new test with the rows' cases.
- `openspec/specs/f8-cli/spec.md` — the requirement pins the four lines, and the "Not waiting" scenario splits by case.

## Risk

`low` — the wording of a failure message plus one read-only Temporal call on that path. The message is spec-pinned public output, but the maintainer chose the wording (that question is what kept this from being designed outright).

## Decisions and assumptions

- **The wording is the draft the maintainer accepted with "both"** (comment 7305379083) — stage when there is one, running otherwise, `ended (<status>)`, `no run <id>`. Exit code 1, nothing signalled, per the issue.
- **A describe that fails reads as "no such run"** — Temporal's describe fails NotFound for an unknown workflow ID, so a catch-all is enough; a network error in this path would print `no run <id>` — same exit code, a harmless misdirection. Matching on the gRPC code is not in the POC.
- **Only `RUNNING` counts as not ended** — every other status prints as `ended (<name>)`. `PAUSED` and `CONTINUED_AS_NEW` are statuses nothing in Factory8 produces (nothing pauses a run; continued-as-new describes the ID's latest run anyway), so the mechanical rule is fine.
- **An empty `stage` reads as no stage** — a flow's state starts `stage: ''` before its first step (`worker/src/flow.ts:33`).
- **The message goes to stderr and the connection isn't closed before the exit** — exactly the current branch's behaviour.
- **`main.ts` stays untested** — the `#19` design set the pattern: I/O stays in `main.ts`, the pure function carries the tests.
- **README untouched** — its "`f8 answer` on a run that isn't waiting prints so and exits 1" stays true; nothing else in-repo matches the old text (the adapter's 409 message is another surface, out of scope).
- Assumed `handle.describe()` gives `info.status.name` as a `'RUNNING' | 'COMPLETED' | …` string — checked against `@temporalio/client`'s published types (`WorkflowExecutionInfo.status.name`).

## Steps

1. Add `an answer to a run that isn't waiting says what it's doing` to `cli/test/run.test.ts` with the rows' cases; run `npm test --workspace @factory8/cli` and watch it fail (`notWaiting` doesn't exist yet).
2. Add `notWaiting` to `cli/src/run.ts`; the test passes.
3. Rewire the answer branch of `cli/src/main.ts` per Files above; the signal path is untouched.
4. Update `openspec/specs/f8-cli/spec.md`: the requirement ends "…it SHALL print why and exit non-zero: the run's current stage when it is running with a `state` to show (`run <run> is on <stage>, not waiting`), else `run <run> is running, not waiting`; `run <run> ended (<status>)` when it has ended; `no run <run>` when it doesn't exist." Split the "Not waiting" scenario into: on a stage, no `state` (an SDLC run), ended, no such run.
5. Run `npm test` and `npm run typecheck`.
