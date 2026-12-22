# Event ID 4625 failed logon

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4625: brute force against one account (RDP, SMB)** (`windows-security-4625-single-account-bruteforce.json`): Use it on a failed logon alert (Security 4625) where one account fails again and again over RDP or the network.
- **Security 4625: password spraying and brute force** (`windows-security-4625-password-spray.json`): Use it on a failed logon alert (Security 4625, or 4771, 4776 or 4740 on a domain controller), above all a burst of them.
<!-- windows-attack-playbooks:end -->
