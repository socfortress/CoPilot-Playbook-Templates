# Ssh port forwarding

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **SSH port forwarding and tunnels on Linux (sshd logs, sockets, histories)** (`linux-ssh-port-forwarding.json`): Use it on an sshd port forwarding alert, an SSH tunnel alert or an SSH login alert on a Linux host.
<!-- linux-attack-playbooks:end -->
