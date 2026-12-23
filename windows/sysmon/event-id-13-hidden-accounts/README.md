# Event ID 13 hidden accounts

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 13: hidden local accounts (UserList, $ names, RID hijacking)** (`windows-sysmon-13-hidden-accounts.json`): Use it on a Sysmon 13 alert on Winlogon\SpecialAccounts\UserList, a 4720 for an account whose name ends in $, or a RID hijacking alert.
<!-- windows-attack-playbooks:end -->
