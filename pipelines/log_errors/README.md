# log_errors

Filters a log, keeping only the lines with the level warning, error, critical, fatal or panic. It understands the usual formats:

```text
2026-01-01 10:00:00 ERROR failed to connect
time=10:00 level=warn msg="disk almost full"
{"severity":"error","msg":"timeout"}
[error] worker stopped
error: file not found
```

```sh
txfs exec -p log_errors -f app.log -o errors.log
```

## Limitations

- **Stack traces are lost.** Only the line that has the level stays, not the ones that follow it.
- **A lowercase "error" in the middle of a sentence does not count**, so "finished without error" stays out. An uppercase one always counts, even in "0 ERROR found".
- **Levels as numbers or single letters are not recognized**, such as `"level":50` or `E/Tag`, nor are levels in other languages.
- **The whole log is read into memory.** For a huge file, filter a part of it at a time.
