# Event ID 5136 directory object modified

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 5136: GPO abuse, shadow credentials, RBCD and AdminSDHolder** (`windows-security-5136-gpo-modification.json`): Use it on a directory service change alert (Security 5136) on a domain controller, above all one on a Group Policy object, msDS-KeyCredentialLink, msDS-AllowedToActOnBehalfOfOtherIdentity or AdminSDHolder.
<!-- windows-attack-playbooks:end -->
