# Community bruteforce

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **SNMP community guessing and SNMP abuse (snmpd, write access, extend)** (`linux-snmp-bruteforce.json`): Use it on an SNMP authentication failure or brute-force alert, or a change of the SNMP configuration, on a Linux host running Net-SNMP.
<!-- linux-attack-playbooks:end -->
