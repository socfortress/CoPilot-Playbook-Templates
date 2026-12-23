# Rsyncd abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Rsync daemon abuse: open modules read or written, exfiltration over rsync** (`linux-rsyncd-abuse.json`): Use it on an rsync daemon alert on a Linux host (failed module logins, module lists from unknown addresses, rsyncd.conf or its secrets file changed, large transfers).
<!-- linux-attack-playbooks:end -->
