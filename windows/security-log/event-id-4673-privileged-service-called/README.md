# Event ID 4673 privileged service called

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4673/4674: sensitive privileges used by an unexpected program** (`windows-security-4673-sensitive-privilege-use.json`): Use it on a Security 4673 or 4674 alert (a privileged service called, an operation on a privileged object), or one on SeDebugPrivilege, SeTcbPrivilege, SeLoadDriverPrivilege or SeBackupPrivilege used outside Windows' own services.
<!-- windows-attack-playbooks:end -->
