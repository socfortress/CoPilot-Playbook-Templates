# Kernel log anomalies

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux kernel log anomalies: unsigned modules, crashes, promiscuous mode, denials** (`linux-kernel-log-anomalies.json`): Use it on a Wazuh alert from a Linux host's kernel log without Tetragon: a kernel module tainting the kernel, a network service crashing (segfault, general protection fault), an interface entering promiscuous mode, AppArmor or SELinux denials, or possible SYN flooding.
<!-- linux-attack-playbooks:end -->
