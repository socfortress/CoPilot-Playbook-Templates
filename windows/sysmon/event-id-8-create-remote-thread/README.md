# windows/sysmon/event-id-8-create-remote-thread

Sysmon event ID 8 (CreateRemoteThread): code injection into another process.

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 8: process injection by CreateRemoteThread** (`windows-sysmon-8-remote-thread-injection.json`): Use it on a Sysmon CreateRemoteThread alert (event 8).
<!-- windows-attack-playbooks:end -->
