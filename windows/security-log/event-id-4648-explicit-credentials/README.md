# Event ID 4648 explicit credentials

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4648: explicit credential misuse and lateral movement** (`windows-security-4648-explicit-credentials.json`): Use it on a Windows explicit-credential logon alert (Security 4648), or one on runas, net use with a password or PsExec -u.
<!-- windows-attack-playbooks:end -->
