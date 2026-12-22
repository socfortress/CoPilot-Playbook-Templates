# Event ID 400 engine state

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **PowerShell 400: downgrade to the PowerShell 2.0 engine** (`windows-powershell-400-version-downgrade.json`): Use it on a Windows PowerShell engine start alert (event 400) showing EngineVersion 2.0, or on a powershell -version 2 command line.
<!-- windows-attack-playbooks:end -->
