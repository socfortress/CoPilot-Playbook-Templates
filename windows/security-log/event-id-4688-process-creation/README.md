# Event ID 4688 process creation

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4688: suspicious process command lines** (`windows-security-4688-suspicious-command-line.json`): Use it on a Windows process creation alert from Security auditing (event 4688), above all on a host without Sysmon: an encoded PowerShell, a Windows binary run with a URL or script (mshta, rundll32, regsvr32, certutil, bitsadmin), a credential tool, or discovery.
<!-- windows-attack-playbooks:end -->
