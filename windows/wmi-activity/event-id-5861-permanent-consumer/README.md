# Event ID 5861 permanent consumer

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **WMI-Activity 5861: permanent WMI event consumer persistence** (`windows-wmi-activity-5861-permanent-consumer.json`): Use it on a WMI-Activity 5861 alert (a permanent WMI event consumer bound), or a 5857 alert about a WMI provider, above all on a host without Sysmon.
<!-- windows-attack-playbooks:end -->
