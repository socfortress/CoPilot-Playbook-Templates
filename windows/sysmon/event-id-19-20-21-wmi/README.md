# Event ID 19 20 21 wmi

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 19/20/21: WMI event subscription persistence** (`windows-sysmon-19-wmi-persistence.json`): Use it on a Sysmon WMI event alert (events 19, 20 or 21), a WMI-Activity 5861 alert, or any alert about a WMI filter, consumer or binding.
<!-- windows-attack-playbooks:end -->
