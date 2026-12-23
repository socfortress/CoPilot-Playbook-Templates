# Event ID 4768 user enumeration

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4768: Kerberos user enumeration and password spraying** (`windows-security-4768-user-enumeration.json`): Use it on a Kerberos user enumeration alert (a burst of Security 4768 with status 0x6, unknown user) or a Kerbrute userenum or passwordspray alert.
<!-- windows-attack-playbooks:end -->
