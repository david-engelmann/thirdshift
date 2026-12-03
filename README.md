# thirdshift

Runs a stocked backlog of agent tasks through a usage window, records what finished and what did not, hands the unfinished items to the next shift, and writes a morning brief of the run.

Thirdshift is a command line tool that works a backlog of agent tasks to a full record. The operator writes the backlog as a JSON file of tasks. The tool claims each task for a worker under a lease, works the tasks inside the run window the operator sets, and records every task as finished or unfinished with its reason. A run ends as a JSON record, as a morning brief in Markdown and JSON, as a resolved record once the operator answers the decisions the brief queued, or as a carried backlog holding exactly the unfinished tasks for the next shift.

[![CI](https://github.com/david-engelmann/thirdshift/actions/workflows/ci.yml/badge.svg)](https://github.com/david-engelmann/thirdshift/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

```console
$ ./target/debug/thirdshift brief --backlog examples/backlog.json
# Morning brief

## What ran

- task-1 - Sort the synthetic inbox - by worker-1 - finished - completed task-1
- task-2 - Draft the synthetic summary - by worker-2 - finished - completed task-2
- task-3 - Rebuild the synthetic index - by worker-1 - unfinished - reason - stub worker could not complete this task
- task-4 - Approve the synthetic release - by worker-2 - finished
- task-5 - File the synthetic report - by worker-1 - finished - completed task-5

## What it produced

- completed task-1
- completed task-2
- completed task-5

## Decisions queued

- decision-task-4 for item task-4 - Release the synthetic build tonight - answer approve or reject

## Counts

- backlog 5
- finished 4
- unfinished 1
- recorded 5

## Stock

- workers 2
- stocked at start 5
- stockouts recorded 0
```

## Run it

Clone the repository, build it, and work the committed backlog inside a four second window on the run's own clock. Four of the five tasks start before the window closes, and the brief records the fifth as unfinished with the window as its reason.

```sh
git clone https://github.com/david-engelmann/thirdshift.git
cd thirdshift
cargo build --quiet
./target/debug/thirdshift brief --backlog examples/backlog.json --window-seconds 4
```

```text
# Morning brief

## What ran

- task-1 - Sort the synthetic inbox - by worker-1 - finished - completed task-1
- task-2 - Draft the synthetic summary - by worker-2 - finished - completed task-2
- task-3 - Rebuild the synthetic index - by worker-1 - unfinished - reason - stub worker could not complete this task
- task-4 - Approve the synthetic release - by worker-2 - finished
- task-5 - File the synthetic report - unfinished - reason - the window closed before this item was started

## What it produced

- completed task-1
- completed task-2

## Decisions queued

- decision-task-4 for item task-4 - Release the synthetic build tonight - answer approve or reject

## Counts

- backlog 5
- finished 3
- unfinished 2
- recorded 5

## Stock

- workers 2
- stocked at start 5
- stockouts recorded 0

## Window

- window seconds 4.0
- elapsed seconds 4.0
- started 4
- unstarted 1
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/thirdshift-windowed-brief-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/thirdshift-windowed-brief-light.svg">
    <img alt="thirdshift morning brief of examples/backlog.json with a four second window, captured from the command above" src="docs/media/thirdshift-windowed-brief-light.svg" width="984">
  </picture>
</p>

Task 3 is marked to fail in the backlog, so the brief records it as unfinished with the worker's reason, and task 4 is a decision task, so it finishes by queueing a decision for the operator.

## Scope and boundaries

| thirdshift does | thirdshift does not |
|---|---|
| Read a backlog of tasks from one JSON file and work it through built-in synthetic workers | Launch or call a real agent, model, or remote service |
| Claim each task it starts for one worker under a lease timed by an injected clock | Read wall time or sleep to wait out a lease |
| Record every task once, as finished with its output or unfinished with its reason | Drop a task or record it twice |
| Queue a decision with approve and reject for each decision task that starts | Answer a decision for the operator |
| Fold the operator's resolutions into the brief and print the resolved record | Change the run history while it folds them in |
| Write a carried backlog holding exactly the unfinished tasks, when the brief joins its backlog exactly, and refuse a brief that records an id twice | Start the next shift by itself |
| Refuse a malformed or unreadable file with one error line and exit code 2, or exit code 1 for a file nested too deeply to read. The error prints the path as given, so a path holding a newline spans more than one line | Write a partial record or brief from a refused file |

## Related repos

These tools sit beside thirdshift in the same fleet operations group. Each one reads recorded files and works on its own.

- [cuesheet](https://github.com/david-engelmann/cuesheet) lists the actions available to an agent at one decision point, in context, and never executes one.
- [forkdrift](https://github.com/david-engelmann/forkdrift) tells whether two recorded artifacts that state the same interface diverge, and reconciles the divergences over recorded branch states.
- [odradek](https://github.com/david-engelmann/odradek) reads a recorded cluster snapshot, sorts its entries into proven zombies and suspects with the evidence for each, and plans a quarantine for a proven zombie.
- [muda](https://github.com/david-engelmann/muda) charges reverted diffs, redone tasks, and fix-forwards to the instruction that caused them.
- [paceghost](https://github.com/david-engelmann/paceghost) reads recorded task runs and field days and prints reports over them.
- [deadheat](https://github.com/david-engelmann/deadheat) races two attempts at the same task and decides the winner from the recorded results.

## Docs

- [How thirdshift works](docs/README.md) covers the backlog, run record, brief, resolutions and carried backlog files, the run window, the five commands, and the exit codes.
- [examples/](examples/README.md) lists every committed file and the command that writes or reads it.
- [docs/media/](docs/media/thirdshift-windowed-brief-light.svg) holds a captured run of the windowed brief command shown above.
- [CONTRACT.md](CONTRACT.md) is the specification every behaviour is held to.

## Install

Thirdshift is a Rust crate that builds from source with cargo.

```sh
git clone https://github.com/david-engelmann/thirdshift.git
cd thirdshift
cargo build
```

The binary lands at target/debug/thirdshift, and the test suite runs with `cargo test`.

## Quickstart

From the repository root, with the committed examples.

```sh
./target/debug/thirdshift brief --backlog examples/backlog.json
```

The command prints the morning brief at the top of this page.

## Usage

### run

`thirdshift run --backlog <file>` works the backlog and prints the run record as JSON, the same content the brief renders, with one entry per task, the outputs the run produced, the decisions it queued, and the counts. With `--result <file>` it also writes the record to that file. With `--window-seconds <seconds>` it bounds the run by a window on its own clock, and every item the window leaves unstarted is recorded as unfinished with the window as its reason, while an item already started keeps its worked outcome.

### brief

`thirdshift brief --backlog <file>` prints the morning brief in Markdown, the block at the top of this page. With `--md <file>` and `--json <file>` it writes the brief in both forms to files instead, and it takes `--window-seconds` with the same reading as run.

### enqueue

`thirdshift enqueue --file <file> --id <id> --title <title>` appends one task to a backlog file, with `--kind` and `--question` setting the fields a plain task leaves at their defaults. A second task with an id the file already holds is refused.

```console
$ ./target/debug/thirdshift enqueue --file backlog.json --id task-6 --title "Sweep the synthetic floor"
enqueued task-6
```

### resolve

`thirdshift resolve --brief <file> --resolutions <file>` folds a resolutions file of verdicts and notes into a brief JSON file and prints the resolved record, with the answers folded in, the answered decisions settled, and the run history untouched.

### carry

`thirdshift carry --backlog <file> --brief <file> --out <file>` joins a brief JSON record against its backlog and writes a carried backlog holding exactly the record's unfinished items, verbatim and in their original order, and prints that backlog. A brief that does not join exactly against the backlog is refused and nothing is written.

```console
$ ./target/debug/thirdshift carry --backlog examples/backlog.json --brief examples/windowed-brief.json --out carried.json
{
  "tasks": [
    {
      "id": "task-3",
      "kind": "fail",
      "question": "",
      "title": "Rebuild the synthetic index"
    },
    {
      "id": "task-5",
      "kind": "work",
      "question": "",
      "title": "File the synthetic report"
    }
  ]
}
```

Every command reads only the files it is handed. A file that is malformed or cannot be read refuses with one error line and exit code 2.

## Status

The tool is complete at the surface its contract describes, with no stubbed or held back part, and the full CI gate runs on every change. Round 10 landed in PR 21, guarding the help short on every command in the tree and closing the root table gap in the long pin. Round 11 landed in PR 23, firing the help battery behind carry in the committed corpus and closing the firing gap its review had recorded. Round 12 landed in PR 25, pinning the preprocess walk's branches by direct unit tests. Round 13 landed in PR 27, firing the carry command behind its states in the committed corpus. Round 14 landed in PR 29, staging the carry check order's unstaged precedence pairs in the committed corpus. Round 15 landed in PR 31, firing the resolve surface's content refusal families behind the resolve command in the committed corpus. Round 16 landed in PR 33, firing the run command behind its work in the committed corpus. Round 17 landed in PR 35, firing the resolve surface's sibling shapes behind the resolve command in the committed corpus. Round 18 landed in PR 37, firing the carry surface's sibling shapes behind the carry command in the committed corpus. Round 19 landed in PR 39, firing the runner's work order and window accounting behind the run command in the committed corpus. Round 20 landed in PR 41, firing the morning brief's Markdown rendering behind the brief command in six committed corpus cases. Round 21 landed in PR 43, firing the reading ladder's refusal families and its depth ceiling behind the run and resolve commands in six committed corpus cases. Round 22 landed in PR 45, firing the window join word and point forms behind the run command in seven committed corpus cases. Round 23 landed in PR 47, firing the null field and check order rules behind the run command in six committed corpus cases. Round 24 landed in PR 49, firing the decision question fallback and the kind dispatch behind the run command in six committed corpus cases. Round 25 landed in PR 51, firing the resolve fold behind the resolve command in six committed corpus cases. Round 26 landed in PR 53, firing the carry join subsets behind the carry command in six committed corpus cases. Round 27 landed in PR 55, firing the run record tie break behind the run command in six committed corpus cases. Round 28 landed in PR 57, firing the entry preparation order behind the run command in six committed corpus cases. Round 29 landed in PR 59, firing the command read order across the run, resolve, and carry commands in six committed corpus cases. Round 30 landed in PR 61, firing the enqueue read order in six committed corpus cases. Round 31 landed in PR 63, firing the command writes on their paths and their order behind the run, brief, and carry commands in six committed corpus cases. Round 32 landed in PR 65, firing the resolve validation chain order behind the resolve command in seven committed corpus cases. Round 33 landed in PR 67, firing the carry order pairs behind the carry command in six committed corpus cases. Round 34 landed in PR 71, firing the task write depth ceiling behind the enqueue and carry commands in six committed corpus cases. Round 35 landed in PR 75, firing the duplicate key rule of the one reader in six committed corpus cases. Round 36 landed in PR 79, firing the resolve of an already resolved record in six committed corpus cases. Round 37 landed in PR 83, firing the float printer's exponent layout in six committed corpus cases. Round 38 landed in PR 87, firing the staged-document float spellings that resolve reprints whole in six committed corpus cases. Round 39 landed in PR 91, firing the string escape spellings of the one reader and the one writer in six committed corpus cases. Round 40 landed in PR 95, firing the tab and carriage return whitespace forms of a staged text in six committed corpus cases. Round 41 landed in PR 99, firing the staged number family in its signed, large, leading-zero, and non-ASCII digit shapes in six committed corpus cases. Round 42 landed in PR 103, firing floats with longer integer parts and plus signs at a number's head in six committed corpus cases. Round 43 landed in PR 107, firing floats carrying both a fraction and an exponent in six committed corpus cases. Round 44 landed in PR 111, firing exponents without a fraction on zero and multi digit integer parts and the capital exponent letter in six committed corpus cases. Round 45 landed in PR 115, firing exponents without a fraction on a zero integer part in six committed corpus cases. Round 46 landed in PR 118, firing exponents without a fraction on a zero integer part in five committed corpus cases. Round 47 landed in PR 120, firing a fraction on a zero integer part in five committed corpus cases. Round 48 landed in PR 125, firing two digit fraction spans that are not plain in eighteen committed corpus cases. Round 49 landed in PR 128, firing a fraction and an exponent composed on a zero integer part in seventy two committed corpus cases. Round 50 landed in PR 132, firing a not plain two digit fraction composed with an exponent on the grounded cells in twenty seven committed corpus cases. Round 51 landed in PR 134, firing a not plain two digit fraction composed with an exponent on the grounded cells of the nonzero integer parts in thirteen committed corpus cases. Round 52 landed in PR 137, firing a not plain two digit exponent without a fraction on the nonzero integer parts in fifteen committed corpus cases. Round 53 landed in PR 143, firing a not plain two digit fraction composed with an exponent on every grounded composed cell of the nonzero integer parts in sixty eight committed corpus cases. Round 54 landed in PR 147, firing a plain one digit fraction on the one digit part in two committed corpus cases. Round 55 landed in PR 151, firing a fraction with a three digit span in twenty four committed corpus cases. Round 56 landed in PR 155, firing a three digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 57 landed in PR 159, firing a four digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 58 landed in PR 163, firing a four digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 59 landed in PR 167, firing a five digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 60 landed in PR 171, firing a five digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 61 landed in PR 175, firing a six digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 62 landed in PR 179, firing a six digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 63 landed in PR 183, firing a seven digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 64 landed in PR 185, firing a seven digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 65 landed in PR 188, firing an eight digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 66 landed in PR 191, firing an eight digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 67 landed in PR 194, firing a nine digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 68 landed in PR 197, firing a nine digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 69 landed in PR 200, firing a ten digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 70 landed in PR 203, firing a ten digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 71 landed in PR 206, firing an eleven digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 72 landed in PR 209, firing an eleven digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 73 landed in PR 212, firing a twelve digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 74 landed in PR 215, firing a twelve digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 75 landed in PR 218, firing a thirteen digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 76 landed in PR 221, firing a thirteen digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 77 landed in PR 224, firing a fourteen digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 78 landed in PR 229, firing a fourteen digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 79 landed in PR 231, firing a fifteen digit fraction span in its bare vocabulary in twenty four committed corpus cases. Round 80 landed in PR 236, firing a fifteen digit fraction span composed with an exponent at every cell of its grid in one hundred forty four committed corpus cases. Round 81 landed in PR 240, firing a sixteen digit fraction span in its bare vocabulary in twenty four committed corpus cases. Closed rounds 81 of 100. Part of the impatient programming portfolio, in the Fleet Operations arc.

## License

MIT. See LICENSE.
