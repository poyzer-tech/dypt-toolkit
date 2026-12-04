# dypt CLI Basics

Use the dypt CLI to inspect, create, update, organize, and complete dypt tasks
from a terminal. Prefer `--json` when the output will be parsed by an agent or
script.

## Install and Auth

Install the published CLI:

```bash
npm install -g @dypt/cli
```

The CLI defaults to the main dypt app. Users normally do not need to configure a
base URL.

Sign in and verify auth:

```bash
dypt auth login
dypt auth status
```

Useful account commands:

```bash
dypt auth status --json
dypt auth logout
dypt version
dypt --version
```

## Inspect Tasks

Use ids when available. Title refs work, but ambiguous titles can fail and ask
for a more precise ref.

```bash
dypt task list
dypt task list --limit 20 --show-path
dypt task get 123
dypt task get 123 --json
dypt task tree 123 --depth 3
dypt task tree 123 --full
dypt task summary 123
```

`summary` is branch-level context. It shows direct-child counts, total
descendant counts, status/priority split, note counts, due-date counts, and
health signals.

## Filter Tasks

`list` supports composable filters. Use these to get ids for bulk operations
rather than adding bespoke one-off commands.

```bash
dypt task list --scope "CLI" --status "not started" --priority high --show-path
dypt task list --parent "CLI" --archived active
dypt task list --scope "Work" --leaves --blocked only
dypt task list --scope "dypt" --deadline-to 2026-05-07 --show-path
dypt task list --title-contains "docs" --archived all
```

Common filters:

- `--status "not started"|"in progress"|"completed"`
- `--priority low|mid|medium|high`
- `--parent <ref>` for direct children
- `--scope <ref>` for all descendants
- `--archived active|archived|all`
- `--leaves`
- `--blocked show|hide|only`
- `--blocking show|hide|only`
- `--deadline-from <date>` and `--deadline-to <date>`
- `--expected-time-from <minutes>` and `--expected-time-to <minutes>`
- `--actual-time-from <minutes>` and `--actual-time-to <minutes>`
- `--limit <n>` and `--cursor <id>` for paging

## Search

Search when you do not know the exact task location.

```bash
dypt task search "CLI docs"
dypt task search "publish" --scope "CLI" --limit 8
dypt task search "CLI docs" publish "release notes"
dypt note search "agent workflow"
```

Every task search reads across the whole account, even with `--scope` (which
narrows the results, not the work); `--parent` reads only that parent's
children. `note search` reads every note. Prefer one or two broad keywords
over a sweep of many variants, and stop once you have what you need. When you
need several task keywords, pass up to 10 to one `task search` call (CLI
0.1.25+), quoting each multi-word query: the call reads the account once and
prints results grouped per query (`--json`: `{ limit, groups: [{ query,
items, nextCursor }] }`). Queries must differ and be at most 80 characters;
the groups share 100 results (10 each for 10 queries), so page a single query
for more. Cursors work with a single query only. When you know the
branch, browse it with `task tree <ref>` or `task list --parent <ref>`, which
read only that branch.

## Create and Update Tasks

Create tasks with useful metadata immediately when known.

```bash
dypt task create "Write CLI docs" --parent 70867 --priority high --deadline 2026-05-05 --expected-time 60
dypt task create "Prepare launch" --deadline 2026-08-01T09:00:00Z --reminder at-deadline --reminder 1d
dypt task update 123 --priority high
dypt task update 123 --deadline 2026-05-05
dypt task update 123 --expected-time 45
dypt task update 123 --actual-time 50
dypt task update 123 --position 2
dypt task update 123 --status completed
```

Use `--note <markdown>` when the task's initial context is already known. Task
and note creation are atomic, so a note failure does not leave an empty task.
For dynamic or multiline text, bypass shell parsing and pass every value as one
argument:

```python
import subprocess

note = """## Context

Ship the CLI and docs together using `dypt version`."""
subprocess.run(
    ["dypt", "task", "create", "Plan release", "--parent", "CLI", "--note", note],
    check=True,
)
```

Do not put dynamic titles or markdown inside a shell command string, including
inside double quotes. After any failed create, search for a partially created
task before retrying.

Use repeatable `--reminder <timing>` options with `--deadline` when reminders
are known during creation. The task, note, and up to three reminders are stored
atomically. Supported timings are `at-deadline`, `15m`, `30m`, `1h`, `2h`,
`3h`, `12h`, `1d`, and `1w`.

Do not set a leaf task to `in progress`. Complete leaf tasks only when done.
Parent `in progress` state is derived from children.

## Tags

Inspect the tag catalogue and add existing tags to tasks:

```bash
dypt tag list --json
dypt tag assign 123 456 --tag project --tag focus --json
dypt tag assign 123 --clear --json
```

### Selected-tag removal

Repeat `--remove <name>` on `tag assign` (CLI 0.2.0+):

```bash
dypt tag assign 123 456 --remove focus --json
dypt tag assign 123 456 --remove focus --remove "deep work" --json
```

Do not substitute a clear-and-readd sequence, which can leave tags missing
after a partial failure.

One command removes every requested tag from every selected task atomically
and preserves their other tags. Removing an existing tag that a task does not
have is a successful no-op. Names use the same case and whitespace normalization
as `--tag`; unknown or inactive names fail before any assignments change.

Choose exactly one mode: repeat `--tag` to add, repeat `--remove` to remove, or
use `--clear` to remove all tags. Modes cannot be combined. Existing tag-edit
permissions and common-owner checks apply; each command is limited to 500 tasks
and 500 task/tag combinations. Human output shows remaining tags. `--json`
returns a tag array for one task or an array of tag arrays for multiple tasks,
in task order.

## Reminders

Use the dedicated reminder commands for existing tasks:

```bash
dypt reminder add 123 at-deadline 1d 1w
dypt reminder list 123
dypt reminder set 123 1h 1d
dypt reminder remove 123 456
```

- `add` preserves existing reminders.
- `set` atomically replaces the complete reminder collection.
- `remove` targets the reminder id shown by `list`.
- Add `--json` to any reminder command for structured verification output.
- Adding and replacing require a task deadline, timings must be unique, and a
  task can have at most three reminders.

## Repeats

Repeat rules make a fresh copy of a task on a schedule (CLI 0.3.0+; owner
only). Run `dypt repeat set --help` before an unfamiliar form.

```bash
dypt repeat get 123 --json
dypt repeat set 123 --frequency yearly --start 2027-03-15 --months mar --dates 15
dypt repeat set 123 --frequency weekly --days mon,thu --start "2026-12-07 09:00"
dypt repeat set 123 --frequency monthly --on "last fri" --months jan,apr,jul,oct
dypt repeat set 123 --end 2030-12-31 --previous archive
dypt repeat stop 123
```

- `set` creates a rule (`--frequency` required) or changes only the options
  given; other options usually keep their saved values. `--copy` replaces the
  whole list; turning deadline copying off also turns roll-forward off, and
  turning it back on turns roll-forward on unless
  `--no-roll-forward-deadlines` is given. Switching frequency resets ungiven schedule details (interval, days,
  months) to the new frequency's defaults; switching between monthly and
  yearly keeps `--dates` or `--on`.
- `--frequency daily|weekly` take `--interval <1-31>`; weekly takes
  `--days mon,thu|weekdays|weekends|all`. Monthly takes `--months` and
  `--dates 1,15` or `--on "<ordinal> <day>"`; yearly takes exactly one month
  (editing a yearly rule with several `--months` and no `--frequency` makes it
  monthly).
- `--start`/`--end` take `YYYY-MM-DD`, `"YYYY-MM-DD HH:mm"` in the user's dypt
  timezone, or an ISO timestamp with an offset. A date-only start is 09:00; a
  date-only end includes that day; `--end none` repeats forever.
- Other options: `--destination <taskRef|home>`, `--copy all|none|<items>`,
  `--[no-]roll-forward-deadlines`, `--[no-]append-date`,
  `--previous keep|archive|delete`.
- `get` shows the rule, its timezone, up to three upcoming copies within four
  years of today or the rule's start (whichever is later), and any recorded
  repeat issue under "Needs attention". dypt's hourly job makes
  at most one copy per due day and never ahead of time.
- Edits never change copies already made. With `--previous archive|delete`,
  each new copy archives or deletes older unarchived copies still linked to
  the rule, so confirm that choice with the user.
- `stop` removes the rule only; the template and existing copies stay. `get`,
  `set` and `stop` on a copy act on the rule that made it.
- Creating or changing a repeat is a task write: do it only when the user asked
  for that schedule, then confirm it with `repeat get`.

## Position and Reorder Tasks

Sibling tasks are displayed in position order in tree views. Use positions to
capture the intended execution or reading order for task trees. Use
dependencies only when one task is genuinely blocked by another.

Move a single task within its current sibling set:

```bash
dypt task update 123 --position 0
```

Preview and then apply a complete sibling order:

```bash
dypt task reorder 103 101 102 --parent 100 --preview
dypt task reorder 103 101 102 --parent 100
```

Use `--parent root` when reordering root-level tasks. Omit `--parent` only when
the provided tasks have an unambiguous shared parent.

## Bulk Updates

Preview bulk updates first when there is any chance the selected ids are wrong.

```bash
dypt task update-many 101 102 103 --priority high --preview
dypt task update-many 101 102 103 --priority high
dypt task update-many 101 102 --parent "CLI"
dypt task update-many 101 102 --archive
dypt task update-many 101 102 --unarchive
dypt task delete-many 101 102 --yes
```

## Notes

Use notes for decisions, handoff context, implementation details, and
acceptance criteria. Use markdown formatting.

```bash
dypt note get 123
```

Pass rich note content as one argument without a shell:

```python
import subprocess

note = """## Context

- This task depends on [#456](#task-456).
- Keep the `codex exec` docs aligned with the CLI README."""
subprocess.run(["dypt", "note", "set", "123", note], check=True)
```

After bulk note writes, read the notes back and confirm the intended markdown
survived unchanged.

Task note aliases also exist:

```bash
dypt task note get 123
dypt task note search "release"
```

## Planning Helpers

Use these when selecting or shaping work in a branch.

```bash
dypt task plan next-actions 70867
dypt task plan focus 70867
dypt task plan metadata 70867
dypt task plan metadata 70867 --leaves-only --priority --deadline --expected-time
```

- `next-actions` lists likely ready tasks and reasons.
- `focus` lists child branches with near-term signals.
- `metadata` finds tasks missing priority, deadline, or expected-time planning
  fields.

## Dependencies

Use dependencies when one task cannot start or finish until another task is
done.

```bash
dypt dep list 123
dypt dep add 123 456
dypt dep remove 123 456
```

`dypt dep add <task> <blocker>` means `<task>` is blocked by `<blocker>`.

## Cleanup

Prefer named cleanup workflows for normal task refs. Preview is the default for
`relocate-and-collapse`; add `--yes` only after the preview matches the intended
changes.

```bash
dypt task cleanup relocate-and-collapse --wrapper "Old wrapper" --tasks 42 43 --to "Canonical branch"
dypt task cleanup relocate-and-collapse --wrapper 100 --tasks 101 --to root --yes --json
```

The lower-level `cleanup preview` and `cleanup apply` commands are for explicit
cleanup plan JSON, not standalone task refs:

```bash
dypt task cleanup preview --plan '{"operations":[{"type":"archive","taskIds":[42]}]}'
dypt task cleanup apply --plan-file /tmp/cleanup-plan.json --yes
```
