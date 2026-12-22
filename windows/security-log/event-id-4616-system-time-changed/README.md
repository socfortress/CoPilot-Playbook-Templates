# Event ID 4616 system time changed

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4616: system time changed by a non-system process** (`windows-security-4616-system-time-changed.json`): Use it on a system time change alert (Security event 4616), or one on Set-Date, SetSystemTime or time slipping.
<!-- windows-attack-playbooks:end -->
