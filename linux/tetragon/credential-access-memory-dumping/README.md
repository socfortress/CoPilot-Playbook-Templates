# Credential access memory dumping

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: credentials dumped from process memory (mimipenguin, LaZagne, gcore)** (`linux-tetragon-memory-credential-dumping.json`): Use it on an alert for a credential dumping tool (mimipenguin, LaZagne, 3snake, swap_digger), a debugger dumping sshd, sudo, a keyring or a browser, a read of /proc/<PID>/mem, or /etc/shadow harvested on a Linux host.
<!-- linux-attack-playbooks:end -->
