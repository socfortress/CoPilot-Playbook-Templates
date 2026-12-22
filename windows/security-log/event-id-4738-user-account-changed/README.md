# Event ID 4738 user account changed

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4738: account weakened for roasting (preauth off, no password, SPN)** (`windows-security-4738-account-flags-weakened.json`): Use it on a user account changed alert (4738), above all one that switches off Kerberos pre-authentication, the password requirement or enables reversible encryption, or on an SPN added to a user account (5136).
<!-- windows-attack-playbooks:end -->
