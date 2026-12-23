# Event ID 1 share hunting

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: file share hunting for secrets (Snaffler, SharpShares, ShareFinder)** (`windows-sysmon-1-share-hunting.json`): Use it on a Sysmon process creation alert (event 1) for Snaffler, SharpShares, PowerView ShareFinder, net view /all or a password search over a network share.
<!-- windows-attack-playbooks:end -->
