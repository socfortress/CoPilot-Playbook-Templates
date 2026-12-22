# Event ID 7036 7040 service state

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **System 7036 / 7040: security, logging or backup service stopped or disabled** (`windows-system-7036-critical-service-stopped.json`): Use it on a service stopped (System 7036) or start type changed (7040) alert for a service the host can't do without: Defender, the Event Log, Sysmon, the Wazuh agent, Velociraptor, an EDR, VSS or a backup agent.
<!-- windows-attack-playbooks:end -->
