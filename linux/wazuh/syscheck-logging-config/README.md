# Syscheck logging config

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh FIM: logging config tampered with (journald, rsyslog, auditd, Wazuh agent)** (`linux-wazuh-syscheck-logging-config.json`): Use it on a Wazuh file integrity alert for rsyslog, syslog-ng, journald, auditd, the Wazuh agent's or logrotate's configuration, or a changed syslog or auditd configuration, on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
