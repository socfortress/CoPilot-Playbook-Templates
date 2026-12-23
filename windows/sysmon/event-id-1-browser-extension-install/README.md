# Event ID 1 browser extension install

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: malicious browser extension side-loaded or force-installed** (`windows-sysmon-1-browser-extension-install.json`): Use it on a Sysmon process creation alert (event 1) for a browser started with --load-extension, or on an alert for a browser extension force-install policy.
<!-- windows-attack-playbooks:end -->
