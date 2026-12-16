---
description: >-
  This module provides an interface for writing console commands for Nails
  applications.
---

# Console

## Making a command

Create a new console command for your app with `make:console`:

```bash
nails make:console book:reviews:sync
```

The name is split on `:`, `/`, or `\` to make the namespace and class. The example above creates `App\Console\Command\Book\Reviews\Sync` in `src/Console/Command/Book/Reviews/Sync.php`, and registers the command as `book:reviews:sync`.

The command shows the class, command name, and path it will create, then asks to confirm. It refuses to overwrite an existing file, and removes any files it created if a later one fails.
