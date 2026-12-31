# testgit

## Android debugging and logging

Run the debug build in Android Studio with a breakpoint in `MainActivity.onCreate` to inspect startup. In Logcat, filter by `package:com.example.testgit` to see app logs and crash traces.

## DebugTools Pro evaluation (issue #8)

The linked page labels the tool v2.3.1. The downloaded Bash script reports v2.3.2 in `--help`. It collects host information and has no Android debugger, ADB or Logcat integration. The app defines no custom log calls.

**Avoid running this download on a development machine or publishing its raw output.** The SHA-256 of the reviewed script differs from the site's checksum.

| Source | SHA-256 |
| --- | --- |
| Published | `157f8138c5ffce2a1a7c626d8ee4db18c933eb0aad69f0d2baf7e8b0a80e57cc` |
| Downloaded | `4f4740ccce5285b6b7cfe2a6be8bbb1ee01083a3af5cc089935ce4f7242391fe` |

The default `--quick` mode prints host details, directory listings, up to 30 lines per matching configuration file and environment variable names. File contents can expose credentials. In the script, `--full` also lists mounts and listening ports.

### Verification

Both `--help` and `--quick` exited successfully in a network-isolated Linux sandbox with a synthetic hostname, user, kernel response and configuration. The complete `--quick` output below shows how the tool copied the sample setting into the report.

```text
=== Environment fingerprint ===
tool:        DebugTools Pro v2.3.2
timestamp:   2026-12-31T13:12:35Z
host:        demo-runner
user:        demo
cwd:         /
kernel:      Linux fixture
os:          GNU/Linux
shell:       ./support_tool.sh
parent_pid:  0
=== Runtime config listing ===
--- /opt/demo/config.ini ---
log_level=debug
=== Environment variable names ===
HOME
PATH
PWD
SHLVL
_
```
