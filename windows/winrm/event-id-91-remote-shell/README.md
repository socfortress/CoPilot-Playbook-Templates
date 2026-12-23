# Event ID 91 remote shell

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **WinRM 91: remote shell and lateral movement (PowerShell remoting, Evil-WinRM)** (`windows-winrm-91-remote-shell.json`): Use it on a WinRM shell created alert (event 91), a process started by wsmprovhost.exe or winrshost.exe, or an Evil-WinRM or PowerShell remoting lateral movement alert on the host the session reached.
<!-- windows-attack-playbooks:end -->
