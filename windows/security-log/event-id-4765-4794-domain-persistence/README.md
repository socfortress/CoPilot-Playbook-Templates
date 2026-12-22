# Event ID 4765 4794 domain persistence

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4765/4794: SID History injection and DSRM backdoor** (`windows-security-4765-sid-history-injection.json`): Use it on a SID History alert (Security 4765, 4766, or a 4738 that writes SID History) or a DSRM password alert (4794) on a domain controller.
<!-- windows-attack-playbooks:end -->
