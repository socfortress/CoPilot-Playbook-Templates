# Rootcheck anomalies

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh rootcheck: trojaned binaries, rootkit files, hidden processes (Linux)** (`linux-wazuh-rootcheck-anomalies.json`): Use it on a Wazuh rootcheck alert (Host-based anomaly detection event) on a Linux host without Tetragon: a trojaned system binary, a known rootkit's file, a process, port or file hidden from the system, a promiscuous interface or a root file anyone can write.
<!-- linux-attack-playbooks:end -->
