# Event ID 1 dcom lateral movement

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: lateral movement over DCOM (MMC20, ShellWindows, Excel, Outlook)** (`windows-sysmon-1-dcom-lateral-movement.json`): Use it on a Sysmon process creation alert (event 1) for a shell started by mmc.exe, EXCEL.EXE, OUTLOOK.EXE or an explorer started by COM (-Embedding), for Impacket dcomexec, or on any DCOM lateral movement alert.
<!-- windows-attack-playbooks:end -->
