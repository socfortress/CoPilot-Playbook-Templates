# Event ID 4624 restricted admin pth

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4624: pass-the-hash over RDP with Restricted Admin mode** (`windows-security-4624-restricted-admin-pth.json`): Use it on a Windows Remote Desktop logon alert (Security 4624, type 10) in Restricted Admin mode, or on DisableRestrictedAdmin being set to 0: the mode lets a stolen NTLM hash open a desktop.
<!-- windows-attack-playbooks:end -->
