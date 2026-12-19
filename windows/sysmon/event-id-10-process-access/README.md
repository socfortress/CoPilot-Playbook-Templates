# Event ID 10 process access

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 10: LSASS access and credential dumping** (`windows-sysmon-10-lsass-access.json`): Use it on a Sysmon process access alert (event 10), above all one on lsass.exe.
<!-- windows-attack-playbooks:end -->
