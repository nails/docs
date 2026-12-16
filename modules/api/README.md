---
description: >-
  This module provides a unified interface for Nails components to provide API
  endpoints.
---

# API

## Console

Two commands scaffold API controllers in `src/Api/Controller/`. Both refuse to overwrite an existing controller, and remove any controllers they created if a later one in the same run fails.

| Command | Creates |
| --- | --- |
| `make:controller:api` | A blank API controller. |
| `make:controller:api:crud` | A CRUD API controller bound to a model. |

```bash
nails make:controller:api Reports
nails make:controller:api Reports,Invoices

nails make:controller:api:crud Book
nails make:controller:api:crud Book,Author app
```

`make:controller:api` takes one or more comma-separated class names.

`make:controller:api:crud` takes one or more comma-separated model names, and an optional model provider (default `app`). Each model must load, or the command fails. The controller is named after the model.

