# Event ID 3 network connection

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 3: command and control beaconing** (`windows-sysmon-3-c2-beaconing.json`): Use it on a Sysmon network connection alert (event 3) from a process that isn't a web browser.
<!-- windows-attack-playbooks:end -->
