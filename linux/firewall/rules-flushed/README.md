# Rules flushed

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: host firewall flushed or opened (iptables, nftables, ufw, firewalld)** (`linux-firewall-rules-flushed.json`): Use it on a Wazuh alert for the firewall of a Linux host emptied or opened: iptables -F or -P INPUT ACCEPT, nft flush ruleset, ufw disable or allow from any, firewall-cmd trusting everything, the firewall's unit stopped or masked, or its saved rules changed.
<!-- linux-attack-playbooks:end -->
