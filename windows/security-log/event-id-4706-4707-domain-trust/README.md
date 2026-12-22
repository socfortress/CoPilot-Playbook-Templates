# Event ID 4706 4707 domain trust

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4706/4707/4716: domain or forest trust created, removed or weakened** (`windows-security-4706-domain-trust-changes.json`): Use it on a domain trust alert (Security 4706 new trust, 4707 trust removed, 4716 trusted domain information modified, 4865-4867 forest trust information) on a domain controller.
<!-- windows-attack-playbooks:end -->
