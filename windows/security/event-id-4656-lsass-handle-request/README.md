# Event ID 4656 lsass handle request

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4656/4663: LSASS memory access without Sysmon** (`windows-security-4656-lsass-handle-request.json`): Use it on an alert for a handle to lsass.exe requested with the right to read its memory (Security 4656 or 4663) on a host without Sysmon.
<!-- windows-attack-playbooks:end -->
