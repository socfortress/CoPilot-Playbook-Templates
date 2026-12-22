# Event ID 4728 4756 domain group changes

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4728/4756: member added to a Tier 0 domain group** (`windows-security-4728-4756-domain-group-add.json`): Use it on a Security 4728 or 4756 alert from a domain controller (a member added to a security-enabled global or universal group), above all one on Domain Admins, Enterprise Admins or Schema Admins, or a 4732 on Account, Server, Print or Backup Operators or DnsAdmins.
<!-- windows-attack-playbooks:end -->
