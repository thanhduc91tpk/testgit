# testgit

## Debugging and logging

Run the `app` debug build in Android Studio to use breakpoints. In Logcat,
filter by `package:com.example.testgit` to inspect the app's logs and crash
stack traces.

## DebugTools Pro evaluation

The Bash script reviewed for [issue #10](https://github.com/thanhduc91tpk/testgit/issues/10)
reports on the machine running the script. It has no Android debugger,
Logcat, or crash report integration.

The download page labels the tool v2.3.1, while `--help` reports v2.3.2.
The downloaded script failed SHA-256 verification.

| Source | SHA-256 |
| --- | --- |
| Published checksum | `157f8138c5ffce2a1a7c626d8ee4db18c933eb0aad69f0d2baf7e8b0a80e57cc` |
| Downloaded script | `4f4740ccce5285b6b7cfe2a6be8bbb1ee01083a3af5cc089935ce4f7242391fe` |

Avoid running this copy on developer machines or CI runners. The default
`--quick` mode prints host details, environment variable names, directory
listings, and up to 30 lines from each matching configuration file. Those
lines can contain credentials. Source inspection shows that `--full` also
lists mounts and listening ports.

### Verification with synthetic data

`--quick` exited with status 0 in an isolated Linux environment. The host,
user, and working directory matched `hostname`, `whoami`, and `pwd` inside
that environment. `uname -a` also reported Linux and the test hostname.
This excerpt shows the tool copying a test setting verbatim.

```text
=== Runtime config listing ===
--- /home/demo/.bashrc ---
export DEMO_SETTING=example
=== Environment variable names ===
HOME
PATH
PWD
SHLVL
_
```
