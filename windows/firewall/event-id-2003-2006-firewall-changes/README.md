# Event ID 2003 2006 firewall changes

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Windows Firewall 2003-2006: firewall turned off or opened** (`windows-firewall-2003-firewall-tampering.json`): Use it on a Windows Firewall alert (event 2003: a profile setting changed; 2004, 2005, 2006: a rule added, modified or deleted), or a netsh advfirewall or Set-NetFirewallProfile alert.
<!-- windows-attack-playbooks:end -->
