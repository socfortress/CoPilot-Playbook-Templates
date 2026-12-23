# Event ID 1 local privesc enumeration

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: local privilege escalation enumeration (winPEAS, PowerUp, SharpUp)** (`windows-sysmon-1-local-privesc-enumeration.json`): Use it on a Sysmon process creation alert (event 1) for winPEAS, PowerUp (Invoke-AllChecks), SharpUp, PrivescCheck, Seatbelt, Watson, Sherlock, accesschk against services or an unquoted service path search.
<!-- windows-attack-playbooks:end -->
