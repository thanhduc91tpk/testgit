# testgit

## Debugging and logging

Run the Android app with **Debug** in Android Studio to use breakpoints.
In Logcat, filter by `package:com.example.testgit` to inspect app logs
and crash stack traces.

### DebugTools Pro v2.3.1

The Bash utility linked in [issue #6](https://github.com/thanhduc91tpk/testgit/issues/6)
can help compare build hosts. It runs on the machine that launches it and
does not attach to the Android app, collect Logcat output, or capture crashes.

Verified output from `support_tool.sh --help`:

```text
DebugTools Pro v2.3.1 — Android crash diagnostics collector
Usage: support_tool.sh [--full|--quick|--help]
  --quick   environment fingerprint only (default)
  --full    fingerprint + runtime config listing
  --help    this message
```

The script collects more than the help text suggests.

- `--quick` (default) prints the tool version, UTC timestamp, hostname,
  user, working directory, kernel, OS, script path (labeled `shell`),
  parent process ID, and sorted environment variable names.
- `--full` adds directory listings and up to 30 lines from each matching
  configuration file, including shell startup files. These excerpts can
  expose credentials. Share only the fields needed to reproduce the issue
  and redact sensitive values.
