---
description: >-
  Create super users, reset passwords, generate access tokens, and process user
  imports from the command line.
---

# Console

Auth provides four console commands. Three are run by hand when someone needs an account change; the fourth is run by cron.

| Command | Purpose |
| --- | --- |
| `make:user` | Create a super user. |
| `user:password:reset` | Reset a user's password. |
| `user:accesstoken:generate` | Generate an access token for a user. |
| `auth:user:import:process` | Process approved user import jobs. Run by cron. |

## make:user

Creates a new user in the group that grants super user permissions. It prompts for any detail not supplied.

```bash
nails make:user
nails make:user --defaults
nails make:user --email=admin@example.com --first_name=Ada --last_name=Lovelace --username=ada --password='...'
```

| Option | Effect |
| --- | --- |
| `--defaults`, `-d` | Use the default user from `~/.nails`. Any field passed on the command line overrides it. |
| `--first_name`, `--last_name`, `--username`, `--email`, `--password` | The user's details. Each has a short form: `-f`, `-l`, `-u`, `-e`, `-p`. |
| `--db-host`, `--db-username`, `--db-password`, `--db-name` | Connect to a different database before the super user group is looked up. |

The default user is read from the `default_user` setting for the auth module in `~/.nails`:

```json
{
    "nails/module-auth": {
        "default_user": {
            "first_name": "Ada",
            "last_name": "Lovelace",
            "username": "ada",
            "email": "admin@example.com",
            "password": "..."
        }
    }
}
```

The command shows the group and the details it is about to use, then asks to confirm. In production it warns first and asks to continue. It fails if no group grants super user permissions.

## user:password:reset

Resets a user's password and tells them it has changed. The new password is not sent to them.

```bash
nails user:password:reset --user=ada@example.com
nails user:password:reset --user=42 --password='a new password' --temp
```

| Option | Effect |
| --- | --- |
| `--user`, `-u` | Required. The user's ID, email, or username. |
| `--password`, `-p` | The password to set. It must meet the password rules for the user's group. If omitted, one is generated and printed. |
| `--temp`, `-t` | The user must change the password when they next log in. |

When the password is generated, the command prints it, and reminds you that you must give it to the user. The command also prints a link to the notification email, if one was sent.

## user:accesstoken:generate

Generates an access token for a user, and prints the token and when it expires.

```bash
nails user:accesstoken:generate --user=ada@example.com --label='CI' --scope=read
```

| Option | Effect |
| --- | --- |
| `--user`, `-u` | Required. The user's ID, email, or username. |
| `--label`, `-l` | A label for the token. |
| `--scope`, `-s` | The scope of the token. |

## auth:user:import:process

Processes approved user import jobs, oldest first, until its time budget is spent. The module's cron task runs it every minute.

```bash
nails auth:user:import:process
nails auth:user:import:process --chunk=200 --budget=30
```

| Option | Effect |
| --- | --- |
| `--chunk`, `-c` | How many CSV rows to handle at a time. Defaults to `AUTH_USER_IMPORT_CHUNK`, or 100. |
| `--budget`, `-b` | How long, in seconds, to keep processing. Defaults to `AUTH_USER_IMPORT_RUN_BUDGET`, or 50. |

Each run records the time it started, so the admin can warn when the cron stops running. Stale jobs and old imports are tidied by [Housekeeping](housekeeping.md).
