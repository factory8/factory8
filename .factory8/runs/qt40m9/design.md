# Design — f8 answer without text: the question, then stdin (#32)

`f8 answer <run>` with no text prints the run's question, then reads the answer from stdin — the issue's third option, because it serves both cases the Problem names: the returning engineer reads what the run asked before answering, and a long or multi-line answer arrives from stdin (`f8 answer k3x9qa < answer.md`, or typed and ended with Ctrl-D). Either single behaviour alone leaves one case unserved. Text on the command line is unchanged, so nothing that works today stops working. The run's state is queried first as today, so a run that isn't waiting still fails fast instead of hanging on an open stdin; a blank answer is refused exactly as in #19, now checked against stdin too.

## Acceptance rows

| Behaviour | Test |
| --- | --- |
| `f8 answer <run>` with no text is a command: `parseArgs` returns it without a `text` | `the arguments: run, run --flow <name>, a malformed flow name, and answer` (updated, `cli/test/run.test.ts`) |
| `f8 answer` with no run at all is still no command | `the arguments: …` (`['answer']` joins the `bad` list) |
| The answer read from stdin loses the medium's whitespace (`yes\n` → `yes`) but keeps inner newlines (`a\n\nb\n` → `a\n\nb`) | `an answer from stdin is trimmed, and blank is none` (new, `cli/test/run.test.ts`) |
| Blank stdin is no answer (#19): the usage prints, the CLI exits 2, and nothing is signalled | `an answer from stdin is trimmed, and blank is none` |
| A text on the command line parses and is refused exactly as before (#19) | `a blank answer is no answer` (existing, untouched) |
| With no text, the CLI prints the run's question (`question: …`, as `f8 run` does) before reading stdin, and reads stdin only then — a run given text never touches it | spec scenarios `Answer`, `Not waiting`, `Answer from stdin` (`openspec/specs/f8-cli/spec.md`): `main.ts` is I/O and has no harness, like `f8 run`'s printing |
| A run that isn't waiting still exits 1 with `run <id> isn't waiting for an answer`, before anything is read | spec scenario `Not waiting` (unchanged) |

## Done when

- Every acceptance row passes.
- `npm test` and `npm run typecheck` pass.

## Files that change

- `cli/src/run.ts` — the answer arm of `Command` gets `text?: string`; `parseArgs` returns the command without a `text` when only the run is given (one arg, so `f8 answer <run> ""` stays the #19 refusal); a new `stdinAnswer(raw)` returns the trimmed text, or undefined when blank.
- `cli/src/main.ts` — the `answer` branch, after the waiting check: when no text was given, print the question (and, on a TTY, a line saying to end with Ctrl-D), read all of stdin, refuse blank with the usage and exit 2, and signal the trimmed text; the usage line becomes `f8 answer <run> [<text>]`.
- `cli/test/run.test.ts` — the updated arguments test and the new stdin test.
- `openspec/specs/f8-cli/spec.md` — the `f8 answer answers a waiting run` requirement gains the no-text form and scenarios `Answer from stdin` (piped file and typed Ctrl-D) and `Blank answer refused` (command line and stdin both).

## Risk

`low` — CLI argument handling and printing in an already-waiting branch; no auth, data model, migration or public API changes, the same class as #19.

## Decisions and assumptions

- **Print the question, then read stdin — the issue's third option.** It is the union of the other two: the returning engineer reads the question, and the long answer comes from stdin. The issue leaves the choice open ("whichever it is") and fixes only the constraints, which this keeps.
- **The waiting check runs before stdin is read.** A run that isn't waiting must exit 1 at once; reading first would hang the engineer on an open stdin for a run that can't be answered.
- **Stdin's text is trimmed; command-line text keeps its spaces.** A trailing newline, or a file's leading blank line, is the medium's, not the answer's — every piped answer would otherwise carry `\n`. On the command line the user typed exactly what they meant, so #19's keep-as-typed rule stands there.
- **Blank is refused with the usage and exit 2, from either path.** One rule from #19, applied to stdin too: Ctrl-D at once, or `< /dev/null`, is a blank answer.
- **The question always prints, to stderr, as `question: …` — the shape `f8 run`'s watcher already prints.** An engineer piping a file still learns what they answered; the Ctrl-D hint prints only when stdin is a TTY, because a piped answer needs no instructions.
- **README and CLAUDE.md keep their wording.** Both show `f8 answer <run> "<text>"`, which keeps working; this repo documents CLI behaviour in the README on its own issue (#20 did), and the issue's scope names the spec, not the docs. `f8 run`'s `answer with:` hint is likewise untouched: the quoted form stays the most copy-pasteable.
- Assumed multi-line answers are fine downstream: the worker's `answer` signal takes any string and the adapter interpolates it into the step's prompt (`adapter/src/main.ts:167`).

## Steps

1. Update `cli/test/run.test.ts`: `parseArgs(['answer', 'k3x9qa'])` returns `{ cmd: 'answer', run: 'k3x9qa' }`, `['answer', 'k3x9qa']` leaves the `bad` list and `['answer']` joins it; add `an answer from stdin is trimmed, and blank is none` with the cases from the acceptance rows. Run `npm test --workspace @factory8/cli` and watch those cases fail.
2. Change `cli/src/run.ts`: make `text` optional on the answer arm, return the command without it when `rest.length === 1`, and add `stdinAnswer`; the tests pass.
3. Change `cli/src/main.ts` per the file list: question, hint, stdin, blank refusal, and the usage line.
4. Update the `f8 answer answers a waiting run` requirement and its scenarios in `openspec/specs/f8-cli/spec.md`.
5. Run `npm test` and `npm run typecheck`.
