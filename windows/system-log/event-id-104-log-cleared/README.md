# Event ID 104 log cleared

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **System 104 / 7040: logs cleared or the Event Log service switched off** (`windows-system-104-system-log-cleared.json`): Use it on a System log cleared alert (System 104), or one on the Windows Event Log service stopped, killed or disabled (7036, 7031, 7034, 7040).
<!-- windows-attack-playbooks:end -->
