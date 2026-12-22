# Event ID 1102 log cleared

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 1102 / System 104: event logs cleared, and what happened just before** (`windows-security-1102-log-cleared.json`): Use it on an event log cleared alert (Security 1102, System 104), or one on wevtutil cl or Clear-EventLog.
<!-- windows-attack-playbooks:end -->
