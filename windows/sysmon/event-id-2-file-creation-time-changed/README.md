# Event ID 2 file creation time changed

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 2: timestomping a dropped file** (`windows-sysmon-2-timestomping.json`): Use it on a Sysmon file creation time changed alert (event 2).
<!-- windows-attack-playbooks:end -->
