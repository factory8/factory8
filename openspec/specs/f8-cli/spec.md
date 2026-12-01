# f8-cli Specification

## Purpose
`f8` is how an engineer drives Factory8 from the terminal (invariant 14, PLT-5). M1 adds `f8 run`.

## Requirements

### Requirement: f8 run starts a run from an issue
`f8 run <issue>`, run in a clone of the repo, SHALL start an SDLC run (`run-workflow` spec, "Run stages") on that repo for the issue. It SHALL wait for the run and print the final review's summary, which ends with the PR's URL. The repo is `https://github.com/<owner>/<repo>`, taken from the clone's `origin` remote whatever its form.

#### Scenario: Issue to ready PR
- **WHEN** the user runs `f8 run 12` in a clone of factory8/factory8
- **THEN** an SDLC run starts for issue #12, and when it finishes the final review's summary is printed, ending with the URL of a PR that is ready for review

#### Scenario: SSH remote
- **WHEN** `origin` is `git@github.com-work:librepod/marketplace.git`
- **THEN** the run's repo is `https://github.com/librepod/marketplace`

#### Scenario: Run fails
- **WHEN** the run fails, including with `changes_requested`
- **THEN** `f8 run` prints the reason and exits non-zero

### Requirement: f8 run --flow ship starts a ship run
`f8 run --flow ship <issue>`, run in a clone, SHALL start a ship run for that issue on the clone's repo. While it waits, it SHALL print each stage change and any open question, together with the `f8 answer` command that replies. When the run ends `ready`, it SHALL print the PR's URL. Otherwise it SHALL print the outcome, the cause and the note, and exit non-zero. Without `--flow`, `f8 run` starts the SDLC run as before.

#### Scenario: Ready
- **WHEN** the user runs `f8 run --flow ship 12` and the run ends `ready`
- **THEN** the stages were printed as they started, and the last line is the PR's URL

#### Scenario: Question
- **WHEN** the run starts waiting for an answer
- **THEN** `f8 run` prints the question and `f8 answer <run> "<text>"`, and keeps waiting

#### Scenario: Malformed flow name
- **WHEN** the user runs `f8 run --flow 9-x 12`
- **THEN** it prints the usage and exits non-zero without starting a run

### Requirement: f8 answer answers a waiting run
`f8 answer <run> "<text>"` SHALL send the text as the answer to that run's open question and exit 0. `f8 answer <run>`, with no text, SHALL print the run's question (`question: …`, as `f8 run` does) and then read the answer from stdin, sending it with the whitespace at its ends removed but its inner newlines kept. A blank answer, on the command line or from stdin, SHALL print the usage and exit non-zero without answering. When the run doesn't exist or isn't waiting, it SHALL print why and exit non-zero, before reading anything: the run's current stage when it is running with a `state` to show (`run <run> is on <stage>, not waiting`), else `run <run> is running, not waiting`; `run <run> ended (<status>)` when it has ended; `no run <run>` when it doesn't exist.

#### Scenario: Answer
- **WHEN** run `k3x9qa` waits on a question and the user runs `f8 answer k3x9qa "use PostgreSQL"`
- **THEN** the run receives the answer and resumes the waiting step

#### Scenario: Not waiting, on a stage
- **WHEN** the user answers run `k3x9qa`, which is running with a current stage and no open question
- **THEN** `f8 answer` prints `run k3x9qa is on <stage>, not waiting` and exits non-zero

#### Scenario: Not waiting, no state to show
- **WHEN** the user answers a running run with no `state` to show, such as an SDLC run
- **THEN** `f8 answer` prints `run k3x9qa is running, not waiting` and exits non-zero

#### Scenario: Not waiting, ended
- **WHEN** the user answers a run that has ended
- **THEN** `f8 answer` prints `run k3x9qa ended (<status>)` — the status lowercased, underscores as spaces — and exits non-zero

#### Scenario: No such run
- **WHEN** the user answers a run that doesn't exist
- **THEN** `f8 answer` prints `no run k3x9qa` and exits non-zero

#### Scenario: Answer from stdin
- **WHEN** run `k3x9qa` waits on a question and the user runs `f8 answer k3x9qa < answer.md`
- **THEN** the question is printed first, and the run receives the file's text with the whitespace at its ends removed

- **WHEN** run `k3x9qa` waits on a question and the user runs `f8 answer k3x9qa`, types an answer, and ends it with Ctrl-D
- **THEN** the question is printed first, and the run receives the typed text with the whitespace at its ends removed

#### Scenario: Blank answer refused
- **WHEN** the answer is blank, given on the command line or read from stdin
- **THEN** `f8 answer` prints the usage and exits non-zero without answering the run

### Requirement: f8 run --flow starts any flow on the repo's queue
`f8 run --flow <name> <issue>` SHALL start the workflow `<name>Workflow` on the clone's repo's queue, `factory8/<owner>/<repo>`, for every name, `sdlc` and `ship` included. A name SHALL start with a lowercase letter and hold only letters and digits. While it waits, `f8` SHALL print stage changes and questions as for a ship run.

#### Scenario: Project flow
- **WHEN** a worker serving factory8/factory8 has `gatedWorkflow` and the user runs `f8 run --flow gated 12` in a clone of it
- **THEN** `gatedWorkflow` starts on `factory8/factory8/factory8` for issue 12, and its stages and questions are printed as they come

#### Scenario: Built-in flow on the repo's queue
- **WHEN** the user runs `f8 run 12` in a clone of librepod/marketplace
- **THEN** `sdlcWorkflow` starts on `factory8/librepod/marketplace`

### Requirement: f8 refuses a run when no worker serves the repo
Before it starts any run, `f8` SHALL check that a worker polls the repo's queue. When none does, it SHALL print that no worker serves the repo, name the queue, and exit non-zero without starting a run.

#### Scenario: No worker
- **WHEN** no worker polls `factory8/librepod/marketplace` and the user runs `f8 run --flow ship 3` in a clone of librepod/marketplace
- **THEN** `f8` prints that no worker serves `factory8/librepod/marketplace`, exits non-zero, and no run exists

### Requirement: f8 ends a run that can't start
When a run's history has a failed workflow task and no completed one, `f8 run` SHALL print the first failure's message, terminate the run, and exit non-zero. A run with a completed workflow task SHALL NOT be terminated, wherever the failure is.

#### Scenario: Flow the worker doesn't have
- **WHEN** the user runs `f8 run --flow gatd 12` and the repo's worker has no `gatdWorkflow`
- **THEN** `f8` prints that the worker's workflow bundle has no `gatdWorkflow`, the run is terminated, and `f8` exits non-zero

#### Scenario: Retry completes on another worker
- **WHEN** during a rollout the old worker fails a run's first workflow task and the new worker completes its retry
- **THEN** `f8` doesn't terminate the run, and watches it

### Requirement: f8 prints a run's result by one rule
When a run succeeds, `f8 run` SHALL print its result's `url` when it is a string, else its `summary` when that is a string, else the result as JSON. When it fails, `f8` SHALL print the failure's type and message and exit non-zero.

#### Scenario: Result with a URL
- **WHEN** a run returns `{ "url": "https://github.com/factory8/factory8/pull/40" }`
- **THEN** the last line `f8 run` prints is that URL

#### Scenario: Result with a summary
- **WHEN** an SDLC run returns its final review's exit, whose `summary` ends with the PR's URL
- **THEN** `f8 run` prints that summary, as before

#### Scenario: Run fails
- **WHEN** a run fails with type `rejected` and message `the human said no`
- **THEN** `f8 run` prints `rejected: the human said no` and exits non-zero
