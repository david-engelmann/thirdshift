# Examples

Every file here is synthetic and written for this repo. The output files are what the commands in the Outputs table write for the inputs beside them.

## Inputs

| File | What it is |
|---|---|
| [backlog.json](backlog.json) | Five tasks. Three work tasks, one task marked to fail, and one decision task |
| [resolutions.json](resolutions.json) | The operator's answer to the decision the brief queues, an approve with a note |

## Outputs

| File | Command that writes it |
|---|---|
| [brief.md](brief.md), [brief.json](brief.json) | `./target/debug/thirdshift brief --backlog examples/backlog.json --md brief.md --json brief.json` |
| [windowed-brief.md](windowed-brief.md), [windowed-brief.json](windowed-brief.json) | `./target/debug/thirdshift brief --backlog examples/backlog.json --window-seconds 4 --md windowed-brief.md --json windowed-brief.json` |
| [resolved.json](resolved.json) | `./target/debug/thirdshift resolve --brief examples/brief.json --resolutions examples/resolutions.json > resolved.json` |
| [windowed-resolved.json](windowed-resolved.json) | `./target/debug/thirdshift resolve --brief examples/windowed-brief.json --resolutions examples/resolutions.json > windowed-resolved.json` |
| [carried-backlog.json](carried-backlog.json) | `./target/debug/thirdshift carry --backlog examples/backlog.json --brief examples/windowed-brief.json --out carried-backlog.json` |

Without a window, only the task marked to fail is unfinished. With a four second window, the last task is also left unstarted, so the carried backlog holds two tasks.

Run them from the repository root after `cargo build`. The brief and carry commands write their files into the current directory, so compare a written file against the committed one.

```sh
./target/debug/thirdshift brief --backlog examples/backlog.json --md brief.md --json brief.json
diff brief.md examples/brief.md
```

The diff prints nothing when they match.

A captured picture of the windowed brief, the first run on the README, lives in [../docs/media/thirdshift-windowed-brief-light.svg](../docs/media/thirdshift-windowed-brief-light.svg), with a dark partner beside it.
