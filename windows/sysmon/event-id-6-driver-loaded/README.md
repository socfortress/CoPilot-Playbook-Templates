# Event ID 6 driver loaded

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 6: vulnerable driver (BYOVD) and rootkit loads** (`windows-sysmon-6-vulnerable-driver.json`): Use it on a Sysmon driver loaded alert (event 6), above all one naming an unsigned or known vulnerable driver.
<!-- windows-attack-playbooks:end -->
