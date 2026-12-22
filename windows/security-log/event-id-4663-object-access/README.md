# Event ID 4663 object access

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4663: credential store read (NTDS.dit, SAM, browser logins)** (`windows-security-4663-sensitive-file-access.json`): Use it on an object access alert (Security 4663 or 4656) naming a credential store: NTDS.dit, the SAM or SECURITY hive, LSA secrets, a browser's saved logins or Credential Manager.
<!-- windows-attack-playbooks:end -->
