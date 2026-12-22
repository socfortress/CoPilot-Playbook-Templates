# Event ID 5001 5007 5013 tampering

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Defender 5001/5007/5013: protection disabled or weakened** (`windows-defender-5001-protection-disabled.json`): Use it on a Microsoft Defender alert for real-time protection disabled (5001), a configuration change (5007) or a change Tamper Protection blocked (5013).
<!-- windows-attack-playbooks:end -->
