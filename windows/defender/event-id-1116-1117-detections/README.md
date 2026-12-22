# Event ID 1116 1117 detections

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Defender 1117/1118/1119: remediation failed, is the threat still active** (`windows-defender-1117-remediation-failed.json`): Use it on a Microsoft Defender Antivirus alert whose action failed (event 1118, 1119) or needs more steps (event 1117 asking for a full scan, a reboot, manual steps or an offline scan).
<!-- windows-attack-playbooks:end -->
