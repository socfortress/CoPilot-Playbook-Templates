# Syscheck system files

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh file integrity: Windows system files changed** (`windows-wazuh-syscheck-windows-system-files.json`): Use it on a Wazuh file integrity (syscheck) alert for a file in the Windows folder, also on hosts without Sysmon.
<!-- windows-attack-playbooks:end -->
