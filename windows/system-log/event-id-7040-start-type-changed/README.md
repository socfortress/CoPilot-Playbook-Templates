# Event ID 7040 start type changed

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **System 7040: security, logging or backup service set to Disabled** (`windows-system-7040-security-service-disabled.json`): Use it on a service start type changed alert (System 7040) for a service that defends, watches or can restore the host: Defender, the firewall, the Event Log, Sysmon, the Wazuh agent, Velociraptor, an EDR, VSS or a backup agent.
<!-- windows-attack-playbooks:end -->
