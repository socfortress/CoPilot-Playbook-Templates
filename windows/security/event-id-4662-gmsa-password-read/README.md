# Event ID 4662 gmsa password read

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4662: gMSA password and KDS root key theft** (`windows-security-4662-gmsa-password-read.json`): Use it on a gMSA password read alert (Security 4662 on msDS-ManagedPassword or on the KDS root key) or a gMSA tooling alert (GoldenGMSA, gMSADumper, DSInternals) on a domain controller.
<!-- windows-attack-playbooks:end -->
