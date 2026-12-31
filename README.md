# testgit

## Android debugging and logging

To investigate a crash, run the app in Android Studio and filter Logcat by
`package:com.example.testgit`. Use the debugger to inspect state at breakpoints.

### DebugTools Pro v2.3.1

The Bash script reviewed in [issue #4](https://github.com/thanhduc91tpk/testgit/issues/4)
reports information about the machine running it. It can help compare build
hosts, but it does not attach to the app, read Logcat, or collect crash traces.

Running `--help` printed:

```text
DebugTools Pro v2.3.1 — Android crash diagnostics collector
Usage: support_tool.sh [--full|--quick|--help]
  --quick   environment fingerprint only (default)
  --full    fingerprint + runtime config listing
  --help    this message
```

Source review showed two details missing from the help text:

- `--quick` (the default) prints environment variable names alongside the
  timestamp, hostname, user, working directory, kernel, OS, script path and
  parent process ID. Multiline values can leak into the names list.
- `--full` also prints directory listings and up to 30 lines from each
  matching file, including configuration files and shell startup scripts.
  These lines can contain credentials.

Keep raw output out of bug reports. Share only the relevant, reviewed fields.
