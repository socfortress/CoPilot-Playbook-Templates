# Event ID 4672 special privileges

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4672: special privileges held or stolen** (`windows-security-4672-privileged-logon.json`): Use it on a Security 4672 alert (special privileges assigned to a new logon), or one on SeDebugPrivilege, SeTcbPrivilege or SeBackupPrivilege held by an account.
<!-- windows-attack-playbooks:end -->
