# Syscheck startup tasks

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh file integrity: Startup folder and scheduled task files changed** (`windows-wazuh-syscheck-windows-startup-tasks.json`): Use it on a Wazuh file integrity (syscheck) alert for a file added to or changed in a Startup folder or under C:\Windows\System32\Tasks, on hosts with or without Sysmon.
<!-- windows-attack-playbooks:end -->
