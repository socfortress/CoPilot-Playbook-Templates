# Event ID 4719 audit policy change

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4719: audit policy weakened** (`windows-security-4719-audit-policy-change.json`): Use it on a system audit policy change alert (Security event 4719), or one on auditpol, a SACL change or event logging turned off.
<!-- windows-attack-playbooks:end -->
