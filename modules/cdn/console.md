# Console

The CDN module provides console commands for importing, auditing, and migrating objects. The monitor commands, `cdn:monitor:usages` and `cdn:monitor:unused`, are covered in [Monitor](monitor.md#console-and-cron).

| Command | Purpose | Scheduled |
| --- | --- | --- |
| `cdn:import` | Import pending items from the import queue. | Every minute |
| `cdn:issues` | Scan objects for missing files and metadata errors. | No |
| `cdn:migrate` | Move objects to a different storage driver. | No |

## cdn:import

Imports the pending items in the import queue, oldest first. Each item's URL is fetched into its bucket. An item is marked `COMPLETE` when it succeeds, or `ERROR` with the message when it fails, and the run moves on to the next item.

```bash
nails cdn:import
```

The module's cron task runs this every minute, so you only need to run it by hand to debug an import.

## cdn:issues

Scans every object for two kinds of problem: a file that is missing from its storage driver, and metadata errors reported by the driver.

```bash
nails cdn:issues
nails cdn:issues --fix
nails cdn:issues --objects=12,34,56
```

| Option | Effect |
| --- | --- |
| `--fix`, `-f` | Attempt to fix metadata errors. Missing files are reported but not fixed. |
| `--objects`, `-o` | Only check these object IDs, as a comma-separated list. |

Each issue and fix is logged to `cdn-issues-YYYY-MM-DD-HH-MM-SS.php` in the application log directory. The command prints the path when it starts.

## cdn:migrate

Moves objects from their current storage driver to another one. It is useful when you change drivers and want existing files to follow.

```bash
nails cdn:migrate
nails cdn:migrate s3
nails cdn:migrate s3 --overwrite
nails cdn:migrate s3 --remove-src
```

| Argument or option | Effect |
| --- | --- |
| `driver` | The driver to migrate to. If omitted, the enabled driver is used. |
| `--overwrite`, `-o` | Overwrite files that already exist on the target driver. Without it, an existing file is not uploaded again. |
| `--remove-src`, `-r` | Delete each original file after it has been migrated. |

The command summarises what will happen, including how many objects will move, how many are already on the target, and how many cannot move because their current driver is not available. It then asks to continue.

Each object is read from its current driver's local path, so an object whose file is not available locally is counted as a failure. Failures are logged to `cdn-migrate-YYYY-MM-DD_HH-MM-SS.php` in the application log directory, and the command prints the path when any object fails.

{% hint style="danger" %}
`--remove-src` deletes the original files. Run the migration without it first, check the results, and only then remove the sources.
{% endhint %}
