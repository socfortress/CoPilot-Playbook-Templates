# Core pattern abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: kernel.core_pattern abused to run code as root (sysctl, /proc/sys)** (`linux-core-pattern-abuse.json`): Use it on an alert for kernel.core_pattern being written (sudo running sysctl, an auditd watch on /proc/sys/kernel/core_pattern, a change of /etc/sysctl.conf or /etc/sysctl.d) on a Linux host.
<!-- linux-attack-playbooks:end -->
