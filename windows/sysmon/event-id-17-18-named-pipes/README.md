# Event ID 17 18 named pipes

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 17/18: C2 named pipes (Cobalt Strike, Metasploit, Covenant, Empire)** (`windows-sysmon-17-c2-named-pipes.json`): Use it on a Sysmon named pipe alert (event 17 or 18) naming a C2 framework's pipe (Cobalt Strike MSSE-*-server, msagent_*, postex_*, status_*; Metasploit msf-pipe; Covenant gruntsvc), on a getsystem or unmanaged PowerShell alert, or on any Cobalt Strike beacon alert.
- **Sysmon 17/18: PsExec-style remote execution pipes (PSEXESVC, RemCom, PAExec)** (`windows-sysmon-17-psexec-pipes.json`): Use it on a Sysmon named pipe alert (event 17 or 18) naming PSEXESVC, RemCom, PAExec, CSExec or winexe pipes, or on any PsExec lateral movement alert on the target host.
<!-- windows-attack-playbooks:end -->
