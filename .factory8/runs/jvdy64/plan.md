# deploy/worker.yaml: its header still says the sandbox tag is updated there (#18)

Since #16 the shared worker serves no repo: `FACTORY8_IMAGES` is `{}` (`deploy/worker.yaml:63`), it runs 0 replicas, and the file's only image tag is its own (`deploy/worker.yaml:53`). Each repo's sandbox tag lives in the Deployment that serves the repo — this repo's in `deploy/projects/factory8.yaml`, whose header already says so. Two living lines still teach the old rule: `deploy/worker.yaml:2` ("Both image tags … import the image and update its tag here") and `AGENTS.md:19`'s trailing sentence ("After importing either image, put its new tag in `deploy/worker.yaml`." — `CLAUDE.md` is a symlink to it). The fix is those two comment lines plus tests that pin them.

**The wording is the owner's call, and the call is settled — not made here.** Asked on #18 (option A, B, or their own text, plus the `AGENTS.md` rider), the owner answered by `f8 answer` to run `pdi0bk` on 2026-11-21: **B**, and yes to the rider — "the shared worker's tag goes in deploy/worker.yaml, and a repo's sandbox tag goes in the Deployment that serves the repo (this repo's: deploy/projects/factory8.yaml)". That answer left no trace on the issue; it survives verbatim in PR #25's design-review comment, which read it from the run's Temporal history. This plan quotes and pins those sentences; any rewording re-opens the owner's call.

**#18 already has a ready PR.** #25 (run `pdi0bk`) implements exactly the change below — same pinned wordings, same tests — on top of today's master tip (`c1644a5`), and was reviewed ready (design SHIP_WITH_FIXES, tests SHIP, code SHIP); it was never merged, and three plan-only drafts followed it (#28, #29, #30). Building this run duplicates #25. The choice — merge #25 and discard this run, or build this and close the others as superseded — is the owner's, made when deciding whether to build; only one PR may stay open against #18.

## Files that change

**`deploy/worker.yaml`** — line 2 only, a comment; no manifest field moves. It becomes, byte for byte, the issue's option B:

```
# Image tags are Nix hashes: after `nix build .#worker-image`, import the image and update its tag here; each repo's sandbox tag (`.#sandbox-image`) goes in the Deployment that serves the repo.
```

The kept half stays true (the worker's tag is a Nix hash, updated here after an import), and "the Deployment that serves the repo" holds both for a repo with its own worker and for one later added to the shared worker.

**`AGENTS.md`** — line 19's trailing sentence `After importing either image, put its new tag in `deploy/worker.yaml`.` only; the rest of the bullet stays. It becomes, byte for byte, the owner's answer as `#25`'s design pinned it (lead-in "After importing," kept from the old sentence):

```
After importing, the shared worker's tag goes in `deploy/worker.yaml`, and a repo's sandbox tag goes in the Deployment that serves the repo (this repo's: `deploy/projects/factory8.yaml`).
```

It then agrees with line 20's rule for `.#project-worker-image`. `CLAUDE.md` is a symlink to `AGENTS.md`, so both copies read fixed with one edit.

**`worker/test/deploy.test.ts`** — new, two tests (the ones #25's tests review passed): each `readFileSync`s its real file — the `readFileSync(new URL('../../…'))` idiom of `worker/test/plugin.test.ts` — and asserts its pinned sentence is present and the stale phrase (`Both image tags`, `put its new tag in`) is absent, so a revert fails `npm test`.

Nothing else. `deploy/projects/factory8.yaml` already states the new rule; README.md's "Before your first run" bullet ("the worker's `FACTORY8_IMAGES` in `deploy/worker.yaml` maps the repo's URL to it") is stale the same way, but neither the issue nor the owner's answer names it — flagged here for the owner, untouched. Echoes in `openspec/changes/`, `docs/briefs/` and `docs/plans/` are history. No spec, site or PRD change: a comment is not specified behavior, and `docs/site/` summarizes the PRD.

## Order of work

1. Settle the overlap before any edit: the owner either merges #25 (this run then ends discarded — nothing below runs) or closes #25, #28, #29 and #30 as superseded, so #18 never carries two live PRs.
2. Write `worker/test/deploy.test.ts` with the two tests above; in `worker/`, `node --test test/deploy.test.ts` and watch both fail on the pinned sentences — red for exactly the designed reason.
3. Replace `deploy/worker.yaml:2` with option B, byte for byte.
4. Replace `AGENTS.md:19`'s trailing sentence with the owner's sentence, byte for byte; both tests green.
5. Grep the repo, excluding `openspec/changes/`, `docs/briefs/`, `docs/plans/` and `.factory8/runs/`: nothing still sends a sandbox tag to `deploy/worker.yaml`.
6. In the dev shell, `npm test` and `npm run typecheck` (the checks `AGENTS.md` names), and `kubectl kustomize deploy/` — the render is identical to master's, because comments don't render, proving no manifest broke.

## Risks

- **Duplicating a ready PR** — the top risk, and the reason this is a draft: #25 is open, reviewed ready, and identical in substance. Step 1 makes two live PRs against #18 impossible.
- **Wording drift.** Both sentences are the owner's, quoted with provenance above; the build copies them byte for byte, and the tests' positive pins make any drift fail `npm test`. The provenance is one hop long — the `f8 answer` survives as #25's design-review quote, not on the issue — and is disclosed above; if the owner wants the call re-made, their reply on the PR replaces it. The build never rewords on its own.
- **A fix too specific to last.** "goes in `deploy/projects/factory8.yaml`" would go wrong the day a second repo joins the shared worker; "the Deployment that serves the repo" holds in both layouts, and both pinned sentences use it.
- **A comment edit that breaks the file.** A lost `#` or a broken line would corrupt the manifest; the kustomize render diff in step 6 cannot hide it.
- **Scope creep.** Two comment lines and one test file. The README bullet stays (the owner's call, not this run's); history stays history; no spec, site or PRD change.

## Proof

- `git diff master...factory8/jvdy64 --stat` shows exactly three product files — `deploy/worker.yaml` (1 line), `AGENTS.md` (1 line), `worker/test/deploy.test.ts` (new) — beside this plan.
- Both new tests red at step 2 for the designed reason and green after steps 3–4; reverting either line fails its test's positive pin, and reintroducing `Both image tags` or `put its new tag in` trips the negative pins.
- `npm test` and `npm run typecheck` pass in the dev shell, and `kubectl kustomize deploy/` renders byte-identical to master's.
- The two lines match the owner's recorded call verbatim (option B on #18; the `f8 answer` quoted by #25's design review), `CLAUDE.md` reads fixed through the symlink, and step 5's grep finds the stale phrasings only in history and run artifacts.

Run: jvdy64
Fixes #18
