# Currency

## Console

### currency:update:exchangerate

Updates the system exchange rate matrix using the configured currency driver. The module's cron task runs it hourly, at five minutes past the hour.

```bash
nails currency:update:exchangerate
```

If no currency driver is defined, the command prints `Currency driver has not been defined` and exits with status 0, without changing any rates. Any other error is printed and exits with a failure status.

