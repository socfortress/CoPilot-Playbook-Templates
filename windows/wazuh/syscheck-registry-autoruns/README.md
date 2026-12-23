# Syscheck registry autoruns

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh syscheck: registry autostart changed (Run, Winlogon, services, IFEO)** (`windows-wazuh-syscheck-windows-registry-autoruns.json`): Use it on a Wazuh registry integrity alert (syscheck) on a Windows host, with or without Sysmon.
<!-- windows-attack-playbooks:end -->
