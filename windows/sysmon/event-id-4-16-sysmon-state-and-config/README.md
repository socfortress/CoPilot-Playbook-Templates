# Event ID 4 16 sysmon state and config

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 4/16: Sysmon tampering (service stopped, driver unloaded, config cleared)** (`windows-sysmon-4-16-sysmon-tampering.json`): Use it on a Sysmon service state (event 4) or configuration state (event 16) alert, or any alert that Sysmon was stopped, unloaded or uninstalled.
<!-- windows-attack-playbooks:end -->
