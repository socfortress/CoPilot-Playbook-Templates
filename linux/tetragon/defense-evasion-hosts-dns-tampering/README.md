# Defense evasion hosts dns tampering

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: /etc/hosts and DNS resolver tampering (hosts, resolv.conf, nsswitch)** (`linux-tetragon-hosts-dns-tampering.json`): Use it on an alert for a change to /etc/hosts, /etc/resolv.conf, systemd-resolved's settings or /etc/nsswitch.conf, or chattr locking them, on a Linux host.
<!-- linux-attack-playbooks:end -->
