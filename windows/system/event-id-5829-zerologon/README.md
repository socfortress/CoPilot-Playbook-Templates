# Event ID 5829 zerologon

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **System 5829: Zerologon (CVE-2020-1472) and Netlogon abuse on a DC** (`windows-system-5829-zerologon.json`): Use it on a Netlogon vulnerable secure channel alert (System 5827 to 5831) on a domain controller, or an alert naming Zerologon or CVE-2020-1472.
<!-- windows-attack-playbooks:end -->
