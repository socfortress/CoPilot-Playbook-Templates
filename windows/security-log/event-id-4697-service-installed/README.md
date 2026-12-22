# Event ID 4697 service installed

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4697: service or driver installed by an attacker** (`windows-security-4697-security-service-install.json`): Use it on a Security log service install alert (4697), above all one from PsExec-style remote execution, an unexpected service or a new kernel driver.
<!-- windows-attack-playbooks:end -->
