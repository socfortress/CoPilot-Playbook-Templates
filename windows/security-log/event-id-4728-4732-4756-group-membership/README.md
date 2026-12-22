# Event ID 4728 4732 4756 group membership

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4728/4732/4756: account added to a privileged group** (`windows-security-4732-privileged-group-add.json`): Use it on a Security 4728, 4732 or 4756 alert (a member added to a security-enabled group), above all one on Administrators, Domain Admins, Enterprise Admins, Backup Operators, DnsAdmins or Remote Desktop Users.
<!-- windows-attack-playbooks:end -->
