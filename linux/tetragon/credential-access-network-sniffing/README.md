# Credential access network sniffing

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: network sniffing and man-in-the-middle (tcpdump, Responder, ettercap)** (`linux-tetragon-network-sniffing.json`): Use it on a Tetragon alert for tcpdump or tshark, a man-in-the-middle tool, or an interface entering promiscuous mode on a Linux host.
<!-- linux-attack-playbooks:end -->
