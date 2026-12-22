# Event ID 5140 5145 share access

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 5140/5145: admin share lateral movement (ADMIN$, C$, PsExec, Impacket)** (`windows-security-5145-admin-share-access.json`): Use it on a network share alert (Security 5140 or 5145) on ADMIN$, C$ or IPC$, or on any lateral movement or tool transfer alert over SMB on the target host.
<!-- windows-attack-playbooks:end -->
