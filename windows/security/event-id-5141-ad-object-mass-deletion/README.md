# Event ID 5141 ad object mass deletion

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 5141: mass deletion of Active Directory objects** (`windows-security-5141-ad-object-mass-deletion.json`): Use it on an Active Directory deletion alert (Security 5141, a directory object deleted; 4743, a computer account deleted; 4730, 4734 or 4758, a group deleted) on a domain controller.
<!-- windows-attack-playbooks:end -->
