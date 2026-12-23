# Event ID 1 backup credential theft

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: backup software credentials stolen (Veeam, Backup Exec, Commvault)** (`windows-sysmon-1-backup-credential-theft.json`): Use it on a Sysmon process creation alert (event 1) for backup credential theft: Veeam-Get-Creds, an SQL query on the VeeamBackup credential table, a CVE-2023-27532 exploit or a shell under Veeam's backup service.
<!-- windows-attack-playbooks:end -->
