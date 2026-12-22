# Event ID 27 28 29 file block

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 27/28/29: blocked executables and file shredding** (`windows-sysmon-27-29-blocked-executable.json`): Use it on a Sysmon file block alert: an executable write blocked (event 27), file shredding blocked (28) or an executable detected (29).
<!-- windows-attack-playbooks:end -->
