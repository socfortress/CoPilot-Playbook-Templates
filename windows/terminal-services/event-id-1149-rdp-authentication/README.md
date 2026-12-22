# Event ID 1149 rdp authentication

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **TerminalServices 1149: RDP authentication from a public or tunnelled address** (`windows-terminalservices-1149-rdp-logon.json`): Use it on a Remote Desktop authentication alert (TerminalServices RemoteConnectionManager 1149, or LocalSessionManager 21, 22 or 25).
<!-- windows-attack-playbooks:end -->
