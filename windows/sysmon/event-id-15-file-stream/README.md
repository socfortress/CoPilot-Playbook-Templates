# windows/sysmon/event-id-15-file-stream

Sysmon event ID 15 (alternate data stream created): Mark-of-the-Web, hidden payloads.

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 15: executable or script downloaded from the internet** (`windows-sysmon-15-downloaded-executable-motw.json`): Use it on a Sysmon file stream alert (event 15) for a Mark of the Web (Zone.Identifier) on a program or script.
- **Sysmon 15: payload hidden in an alternate data stream** (`windows-sysmon-15-hidden-ads-payload.json`): Use it on a Sysmon file stream alert (event 15) or any alert about an alternate data stream.
<!-- windows-attack-playbooks:end -->
