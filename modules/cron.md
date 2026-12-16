---
description: This module provides an explicit API for scheduling console commands.
---

# Cron

The runner writes to `application/logs/cron-YYYY-MM-DD.php`. A minute in which no task executes produces no log lines. Tasks that run are logged with their exit status and duration.

A task class can set `const LOG_OUTPUT = false` (the default is `true`) when the command already writes its own log. The cron log then keeps the start line, exit code, and duration, and copies the command output only when the exit code is not 0. `Nails\Housekeeping\Cron\Task\Run` sets this.

While a task still holds its process slot, the runner logs the skip once when it starts and once, with a count and duration, when the slot frees. It does not log the skip on the minutes in between.

Captured output written to the log has ANSI colour codes and banner rules removed, and every entry ends with a newline.

## Console

### cron:run

Executes every cron task that is due. It is designed to be called every minute from the server's crontab:

```bash
* * * * * cd /path/to/app && nails cron:run
```

| Option | Effect |
| --- | --- |
| `--output` | Send output to the terminal rather than the cron log. |

A task that is not due, is disabled, or is set to run in another environment does not execute and produces no log line. Skipped tasks that still hold a process slot are logged as described in the section on skipped tasks, above.

### cron:list

Lists every discovered task with its description, component, cron expression, and the console command or `execute()` method it runs. Disabled tasks are flagged. Use it to check that a new task has been discovered.

```bash
nails cron:list
nails cron:list cdn
```

The optional `component` argument is a regular expression, matched against component slugs. The command fails if any task is misconfigured: an empty or invalid cron expression, an unknown console command, or no command and no `execute()` method.

### make:cron:task

Creates a new cron task class in `App\Cron\Task`, in `src/Cron/Task/`.

```bash
nails make:cron:task Reports/Nightly
```

Separate namespace parts with `/`. The example creates `App\Cron\Task\Reports\Nightly`. Several names can be given, separated by commas. The command refuses to overwrite an existing task, and removes any tasks it created if a later one fails.

