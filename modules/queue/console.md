---
description: >-
  Console commands for running workers, executing a single job by hand, and
  cleaning up stale workers and old jobs.
---

# Console

The queue module provides three console commands, all run via `nails` from the project root.

| Command | Purpose |
|---|---|
| `queue:work` | Run a long-lived worker that polls for and executes jobs. |
| `queue:run` | Run a single job in the current process for debugging. |
| `queue:clean` | Delete stale workers, reset stuck jobs, and rotate old jobs. |

## queue:work

Start a worker process that polls for `PENDING` jobs and runs them one at a time.

```bash
#  The default queue
nails queue:work

#  By alias, two queues in one worker
nails queue:work --queue=default --queue=reports

#  By class name
nails queue:work --queue='App\Queue\Queues\Reports'
```

| Option | Effect |
|---|---|
| `--queue` | A [queue](queues.md) alias or class name to work. Repeat the option to work several queues. Defaults to `default`. |

A worker only takes jobs from the queues it was started with. The built-in `priority` queue is not served by the default worker, so [start one for it](queues.md#priority).

In production, run `queue:work` under a [process manager](process-managers.md) rather than by hand. See [Workers](workers.md) for the worker lifecycle, polling backoff, logging, and graceful shutdown (`SIGTERM` / `SIGINT`).

## queue:run

Run one job's task in the current process. Use it to reproduce a failure with a debugger or `var_dump()`.

```bash
nails queue:run 481
```

| Argument | Effect |
|---|---|
| `job` | Required. The ID of the job to execute. |

The command prints the job's ID, queue, task, and payload, registers a short-lived worker for the job's queue, calls `setup()`, runs the task, and unregisters the worker.

It does not modify the job row: status, attempts, and errors are left as they were. A task that throws prints `ERROR: …` and the command still exits 0. The job can be in any status, including `COMPLETE`. Running a `PENDING` job by hand can run it twice if a worker picks it up at the same time.

## queue:clean

Repair what a crashed or killed worker leaves behind and delete old job rows.

```bash
nails queue:clean
```

The command takes no arguments or options and runs three steps in order:

| Step | What it does |
|---|---|
| Stale workers | Deletes workers whose heartbeat is more than `QUEUE_WORKER_HEARTBEAT_STALE` seconds old. |
| Stuck jobs | Puts `RUNNING` jobs that no longer belong to a worker back in `PENDING`. Because deleting a worker removes its row, the previous step feeds this one. `attempts` is not changed. |
| Old jobs | Deletes `COMPLETE` jobs older than `QUEUE_JOB_ROTATE_COMPLETE_DAYS` and `FAILED` jobs older than `QUEUE_JOB_ROTATE_FAILED_DAYS`, counted from when they finished. `0` turns that deletion off. |

The module registers `queue:clean` as a [cron](../cron.md) task (`*/5 * * * *`) that runs every five minutes, so there is nothing to schedule as long as the cron runner is active. See [When a worker dies](workers.md#when-a-worker-dies) for how recovery timing works.
