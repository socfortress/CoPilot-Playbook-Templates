# Port scan

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: port scans and probing in the firewall logs (iptables, ufw, firewalld)** (`linux-firewall-port-scan.json`): Use it on a Wazuh firewall or scan alert (many firewall drops from one source, a network, sshd or web scan) on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
