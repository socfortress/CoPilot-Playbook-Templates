# Event ID 5136 shadow credentials

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 5136: Shadow Credentials (msDS-KeyCredentialLink written, then PKINIT)** (`windows-security-5136-shadow-credentials.json`): Use it on a Shadow Credentials alert: a key written to an account's msDS-KeyCredentialLink (Security 5136) on a domain controller, or Whisker, pyWhisker or certipy shadow seen.
<!-- windows-attack-playbooks:end -->
