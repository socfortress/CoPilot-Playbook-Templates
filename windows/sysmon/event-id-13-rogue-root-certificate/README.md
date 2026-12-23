# Event ID 13 rogue root certificate

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 13: Rogue root certificate installed (ROOT, AuthRoot stores)** (`windows-sysmon-13-rogue-root-certificate.json`): Use it on a Sysmon registry alert (event 13) on a root certificate store, or on certutil -addstore root or Import-Certificate into a Root store.
<!-- windows-attack-playbooks:end -->
