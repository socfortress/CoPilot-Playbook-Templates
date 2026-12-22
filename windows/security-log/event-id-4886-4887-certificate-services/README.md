# Event ID 4886 4887 certificate services

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4887: AD CS certificate abuse (ESC1, ESC4, ESC6, PKINIT)** (`windows-security-4887-adcs-certificate-abuse.json`): Use it on a Certificate Services alert (4886 or 4887 certificate requested or issued, 4899 or 4900 template changed) on a certificate authority, or on an alert naming Certipy, Certify or ForgeCert on a workstation.
<!-- windows-attack-playbooks:end -->
