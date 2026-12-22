# Event ID 4692 4693 dpapi

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4692/4693/4662: DPAPI domain backup key theft and master key abuse** (`windows-security-4692-dpapi-backup-key.json`): Use it on a DPAPI alert: the domain backup key (BCKUPKEY secret) read on a domain controller (4662), a master key backup or recovery (4692, 4693), or DPAPI tooling.
<!-- windows-attack-playbooks:end -->
