# Event ID 4776 ntlm credential validation

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4776: NTLM brute force and password spraying** (`windows-security-4776-ntlm-bruteforce.json`): Use it on an NTLM credential validation alert (Security 4776), above all a burst of failures on a domain controller or on a server's local accounts.
<!-- windows-attack-playbooks:end -->
