# Event ID 1 wsl abuse

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: Linux tools run through WSL (wsl.exe, bash.exe) to evade Windows** (`windows-sysmon-1-wsl-abuse.json`): Use it on a Sysmon process creation alert (event 1) for wsl.exe, bash.exe or a WSL distribution running a command.
<!-- windows-attack-playbooks:end -->
