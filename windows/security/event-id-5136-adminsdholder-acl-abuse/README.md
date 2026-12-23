# Event ID 5136 adminsdholder acl abuse

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 5136: AdminSDHolder and domain ACL abuse (DCSync rights granted)** (`windows-security-5136-adminsdholder-acl-abuse.json`): Use it on a directory permission change alert (Security 5136 on nTSecurityDescriptor, 4670, or an AdminSDHolder or DCSync rights alert) on a domain controller.
<!-- windows-attack-playbooks:end -->
