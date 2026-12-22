# Event ID 9 raw access read

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 9: raw disk reads to steal NTDS.dit, SAM or SYSTEM** (`windows-sysmon-9-raw-disk-access.json`): Use it on a Sysmon raw access read alert (event 9), or on any alert about NTDS.dit, the SAM hive or shadow copies being copied.
<!-- windows-attack-playbooks:end -->
