# Event ID 3002 protection failure

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Defender 3002/2001/2003: protection or update failure, tampering check** (`windows-defender-3002-realtime-protection-failure.json`): Use it on a Microsoft Defender alert for a real-time protection feature that failed (3002) or a security intelligence or engine update that failed (2001, 2003).
<!-- windows-attack-playbooks:end -->
