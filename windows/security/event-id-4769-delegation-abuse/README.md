# Event ID 4769 delegation abuse

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4769: Kerberos delegation abuse (S4U tickets, RBCD)** (`windows-security-4769-delegation-abuse.json`): Use it on a Kerberos delegation alert: a service ticket requested through S4U2Proxy (Security 4769 with transited services), resource-based constrained delegation written on a computer (5136), or Rubeus s4u, getST or KrbRelayUp on a workstation.
<!-- windows-attack-playbooks:end -->
