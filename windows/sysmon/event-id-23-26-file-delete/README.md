# windows/sysmon/event-id-23-26-file-delete

Sysmon event IDs 23 and 26 (file deleted): evidence removal, wipers.

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 23/26: anti-forensics cleanup (logs cleared, tools and traces deleted)** (`windows-sysmon-23-anti-forensics-cleanup.json`): Use it on a Sysmon file deletion alert (event 23 or 26), above all one on Prefetch, the PowerShell history, an event log or a tool in a user folder, or on an event log cleared alert.
- **Sysmon 23/26: mass file deletion (wiper or ransomware)** (`windows-sysmon-23-mass-file-deletion.json`): Use it on a Sysmon file deletion alert (event 23 or 26), above all many user documents deleted by one process.
<!-- windows-attack-playbooks:end -->
