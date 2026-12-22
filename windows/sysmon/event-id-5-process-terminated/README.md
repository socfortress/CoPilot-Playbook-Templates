# Event ID 5 process terminated

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 5: security tools terminated (AV, EDR, Sysmon, Wazuh, Velociraptor)** (`windows-sysmon-5-security-tool-terminated.json`): Use it on a Sysmon process terminated alert (event 5) for a security tool: MsMpEng.exe, MsSense.exe, Sysmon, the Wazuh agent, Velociraptor or another EDR sensor.
<!-- windows-attack-playbooks:end -->
