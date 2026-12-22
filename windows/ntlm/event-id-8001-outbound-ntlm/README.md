# Event ID 8001 outbound ntlm

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **NTLM 8001: outbound NTLM, coercion, relay and hash leakage** (`windows-ntlm-8001-outbound-ntlm.json`): Use it on an outgoing NTLM alert (NTLM/Operational 8001) or an authentication coercion alert (PetitPotam, PrinterBug, DFSCoerce).
<!-- windows-attack-playbooks:end -->
