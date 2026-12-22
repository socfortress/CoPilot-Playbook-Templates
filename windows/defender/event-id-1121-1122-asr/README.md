# Event ID 1121 1122 asr

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Defender 1121/1122: Attack Surface Reduction block, real payload or noise** (`windows-defender-1121-asr-block.json`): Use it on a Microsoft Defender Attack Surface Reduction alert (event 1121 blocked, 1122 audited): Office or Outlook child processes, executable content from email, obfuscated or downloaded scripts, credential theft from LSASS.
<!-- windows-attack-playbooks:end -->
