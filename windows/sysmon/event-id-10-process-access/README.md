# Event ID 10 process access

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 10: LSASS access and credential dumping** (`windows-sysmon-10-lsass-access.json`): Use it on a Sysmon process access alert (event 10), above all one on lsass.exe.
- **Sysmon 10: browser and password manager memory access** (`windows-sysmon-10-browser-memory-access.json`): Use it on a Sysmon process access alert (event 10) on a browser (Chrome, Edge, Firefox, Brave, Opera) or a password manager (KeePass, KeePassXC, 1Password, Bitwarden).
- **Sysmon 10: process injection and hollowing (write access to another process)** (`windows-sysmon-10-process-hollowing-access.json`): Use it on a Sysmon process access alert (event 10) where a script host, an Office application or an unusual program opened a process other than LSASS with write and thread rights (0x1F3FFF, 0x1FFFFF, 0x143A).
<!-- windows-attack-playbooks:end -->
