# Event ID 1 potato privesc

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: Potato privilege escalation from a service account to SYSTEM** (`windows-sysmon-1-potato-privesc.json`): Use it on a Sysmon process creation alert (event 1) for JuicyPotato, RoguePotato, GodPotato, PrintSpoofer or a SYSTEM process started by a service account.
<!-- windows-attack-playbooks:end -->
