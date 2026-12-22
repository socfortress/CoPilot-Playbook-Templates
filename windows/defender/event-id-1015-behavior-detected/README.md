# Event ID 1015 behavior detected

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Defender 1015: behaviour detection of injection, credential theft or ransomware** (`windows-defender-1015-behavior-detection.json`): Use it on a Microsoft Defender Antivirus suspicious behaviour alert (event 1015), above all one naming an LSASS dump, injection, Cobalt Strike or ransomware.
<!-- windows-attack-playbooks:end -->
