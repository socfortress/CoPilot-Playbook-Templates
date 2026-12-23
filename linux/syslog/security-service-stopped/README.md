# Security service stopped

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: security and logging services stopped (auditd, rsyslog, Wazuh agent)** (`linux-security-service-stopped.json`): Use it on a Wazuh alert for a security or logging service stopped, disabled or masked on a Linux host without Tetragon: the Wazuh agent stopped or disconnected, auditd, rsyslog, journald, AppArmor or the firewall switched off.
<!-- linux-attack-playbooks:end -->
