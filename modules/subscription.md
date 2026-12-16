---
description: Handle recurring payments easily using a variety of payment providers.
---

# Subscription

## Console

### subscription:renew

Renews the subscription instances due on a given date. The module's cron task runs it daily at 01:01 without a date, so it renews instances due today.

```bash
nails subscription:renew --date=2026-12-16
```

| Option | Effect |
| --- | --- |
| `--date`, `-d` | The date renewals are due. Parsed by PHP's `DateTime`, so any format it understands works. |

The command lists each instance due for renewal, showing the customer, the old package, and the new package if it is changing. It then asks for confirmation before renewing them. Each renewal is logged to the subscription log. A failed renewal is printed against its instance and the run moves on to the next one. The command exits with status 0 once it has processed the list.

