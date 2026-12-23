# Defense evasion ptrace injection

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: ptrace process injection (gdb, injectors, /proc/PID/mem, LD_PRELOAD)** (`linux-tetragon-ptrace-injection.json`): Use it on an alert for a debugger attaching to another process, a ptrace injector, a write to /proc/<PID>/mem, LD_PRELOAD set for one service or kernel.yama.ptrace_scope lowered on a Linux host.
<!-- linux-attack-playbooks:end -->
