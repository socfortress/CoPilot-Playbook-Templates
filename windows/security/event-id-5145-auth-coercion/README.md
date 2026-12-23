# Event ID 5145 auth coercion

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 5145: authentication coercion (PetitPotam, PrinterBug, DFSCoerce)** (`windows-security-5145-auth-coercion.json`): Use it on an authentication coercion alert: Security 5145 naming the efsrpc, lsarpc, spoolss, netdfs or FssagentRpc pipe on a domain controller or server, or a PetitPotam, PrinterBug, DFSCoerce or ShadowCoerce detection.
<!-- windows-attack-playbooks:end -->
