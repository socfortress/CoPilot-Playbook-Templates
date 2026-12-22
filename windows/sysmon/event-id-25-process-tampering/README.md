# Event ID 25 process tampering

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 25: process tampering (hollowing, doppelganging, herpaderping, ghosting)** (`windows-sysmon-25-process-tampering.json`): Use it on a Sysmon process tampering alert (event 25, Image is replaced or Image is locked for access).
<!-- windows-attack-playbooks:end -->
