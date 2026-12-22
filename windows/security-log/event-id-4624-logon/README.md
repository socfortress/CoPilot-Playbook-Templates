# Event ID 4624 logon

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4624: pass-the-hash and overpass-the-hash logons** (`windows-security-4624-pass-the-hash.json`): Use it on a Windows logon alert (Security 4624) that may be a stolen hash or key in use: an NTLM network logon, Wazuh's "possible pass-the-hash" rule, or a logon of type 9 (seclogo).
- **Security 4624: service or computer account used interactively** (`windows-security-4624-service-account-interactive.json`): Use it on an alert for a service or computer account logging on interactively, over Remote Desktop or from a new workstation (Security 4624).
- **Security 4624: suspicious Remote Desktop logon** (`windows-security-4624-rdp-logon.json`): Use it on a Remote Desktop logon alert (Security 4624, logon type 10 or 7).
<!-- windows-attack-playbooks:end -->
