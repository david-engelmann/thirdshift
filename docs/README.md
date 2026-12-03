# How thirdshift works

Thirdshift works one shift of agent tasks to a full record. The operator stocks a backlog, the tool works it through a queue of workers inside a run window, and the shift ends as a record of what finished and what did not, a morning brief, the operator's answers to the decisions the brief queued, and a carried backlog for the next shift. Every step reads and writes plain JSON or Markdown files, and nothing runs outside the tool.

[CONTRACT.md](../CONTRACT.md) is the specification. This page is a reader's guide to it, and where the two differ the contract wins.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/thirdshift-windowed-brief-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="media/thirdshift-windowed-brief-light.svg">
    <img alt="thirdshift morning brief of examples/backlog.json with a four second window, captured from the first run" src="media/thirdshift-windowed-brief-light.svg" width="984">
  </picture>
</p>

## In this tree

| Document | What it covers |
|---|---|
| This page | The backlog, run record, brief, resolutions and carried backlog, the run window, the five commands, and the exit codes |
| [../examples/README.md](../examples/README.md) | Every committed input and output, and the command that writes or reads it |
| [media/thirdshift-windowed-brief-light.svg](media/thirdshift-windowed-brief-light.svg) | Captured output of `./target/debug/thirdshift brief --backlog examples/backlog.json --window-seconds 4`, the first run |
| [../CONTRACT.md](../CONTRACT.md) | The specification every behaviour is held to |

## One shift, end to end

```
backlog.json
  -> run or brief      the run record, the brief in Markdown and JSON
  -> resolve           the resolved record, decisions answered
  -> carry             the carried backlog, the unfinished tasks only
  -> next shift
```

## The backlog

A backlog is a JSON object with a `tasks` list. Each task has an id, a title, a kind, and a question.

```json
{"id": "task-4", "title": "Approve the synthetic release", "kind": "decision", "question": "Release the synthetic build tonight"}
```

| Kind | What the worker does |
|---|---|
| `work` | Finishes the task and produces an output line, `completed <id>` |
| `fail` | Leaves the task unfinished with the reason `stub worker could not complete this task` |
| `decision` | Finishes the task by queueing a decision with the task's question, or its title when the question is empty, and the answers approve and reject |

The workers are built in and synthetic. They exist so the queue, the claims, the record and the brief can be exercised end to end, and they never call out to a real agent.

`thirdshift enqueue --file <file> --id <id> --title <title>` appends one task and creates the file when it does not exist. `--kind` and `--question` set the other two fields, which default to `work` and an empty question. A second task with an id the file already holds is refused.

## The queue and the run

The runner registers its workers, stocks the queue, and hands out tasks only through claims. A claim holds a task for exactly one worker under a lease, and the lease expires on the clock the run is given. The command line always runs on the deterministic `FakeClock`, which never reads wall time. A library caller may inject another clock, and `SystemClock` reads wall time. A worker that asks for work when nothing is left raises a stockout, which the record counts rather than hiding.

Every task in the backlog appears exactly once in the run record, as finished with its output or unfinished with a reason, and the counts add up to the size of the backlog. Lists are ordered by task id and no wall time is recorded, so on `FakeClock`, as the command line runs, the same backlog with the same options always gives byte identical output. A library run on a wall clock such as `SystemClock` carries no such guarantee, since its leases and its run window follow wall time.

### The run window

`--window-seconds <seconds>` bounds the run by a window on the run's own clock. A task the window leaves unstarted is recorded as unfinished with the reason `the window closed before this item was started`, and a task already started keeps its worked outcome. The brief then gains a Window section with the window, the elapsed time, and the started and unstarted counts.

## The record and the brief

`thirdshift run --backlog <file>` prints the run record as JSON with the entries, the outputs produced, the decisions queued, and the counts. `--result <file>` also writes it to a file.

`thirdshift brief --backlog <file>` works the same run and prints the morning brief in Markdown. `--md <file>` and `--json <file>` write the Markdown and JSON forms to files instead. Both forms carry the same content.

| Brief section | What it lists |
|---|---|
| What ran | Each task with its worker and outcome, and the reason for an unfinished one |
| What it produced | The output lines of the finished work tasks |
| Decisions queued | Each decision with its id, task, question, and the two answers |
| Counts | Backlog, finished, unfinished, recorded |
| Stock | Workers, tasks stocked at the start, stockouts recorded |
| Window | Only with a window, the window, elapsed time, started and unstarted counts |

## Resolving decisions

The operator answers queued decisions in a resolutions file, one verdict and note per decision.

```json
{"resolutions": [{"decision": "decision-task-4", "note": "Synthetic build approved for the overnight run", "verdict": "approve"}]}
```

`thirdshift resolve --brief <file> --resolutions <file>` reads a brief JSON file and the resolutions and prints the resolved record. The answers are folded in and the answered decisions settled, and the run history is left as it was.

## Carrying the unfinished work

A run record entry carries no kind and no question, so the next backlog cannot be rebuilt from the record alone. `thirdshift carry --backlog <file> --brief <file> --out <file>` joins a brief JSON record against its original backlog, writes a carried backlog holding exactly the unfinished tasks, verbatim and in their original order, and prints it. A brief that does not join exactly against the backlog is refused and nothing is written.

## Exit codes

| Status | Meaning |
|---|---|
| 0 | The command did its work and printed or wrote its document |
| 2 | A refusal, with one error line on standard error (the path is printed as given, so a path holding a newline spans more than one line), or a malformed invocation such as a missing required argument, with the argument error and a usage line on standard error |
| 1 or 120 | An output that could not be written or flushed, or an input file nested too deep to read |

```console
$ ./target/debug/thirdshift run --backlog nope.json
error - backlog file cannot be read, nope.json
```

## Where it lives in the source

| Part | File |
|---|---|
| The queue, workers, claims and leases | [src/queue.rs](../src/queue.rs) |
| The injected clocks | [src/clock.rs](../src/clock.rs) |
| The runner and the run window | [src/runner.rs](../src/runner.rs) |
| The brief in Markdown and JSON | [src/brief.rs](../src/brief.rs) |
| Resolving decisions | [src/resolve.rs](../src/resolve.rs) |
| The carried backlog | [src/carry.rs](../src/carry.rs) |
| Reading the backlog, brief and resolutions files | [src/reading.rs](../src/reading.rs) |
| Command line and exit codes | [src/main.rs](../src/main.rs) |
