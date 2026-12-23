# Event ID 4964 special groups logon

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4964: Special Groups account logon (admins, break-glass, services)** (`windows-security-4964-special-groups-logon.json`): Use it on a Security 4964 alert (special groups assigned to a new logon: a watched domain admin, break-glass or service account logged on).
<!-- windows-attack-playbooks:end -->
