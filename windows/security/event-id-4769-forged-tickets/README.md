# Event ID 4769 forged tickets

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4769: forged Kerberos tickets (golden and silver tickets)** (`windows-security-4769-forged-tickets.json`): Use it on a forged Kerberos ticket alert: a golden or silver ticket, Mimikatz kerberos::golden, Rubeus golden or silver, Impacket ticketer, or a logon whose account domain is wrong.
<!-- windows-attack-playbooks:end -->
