# Ssh key auth anomalies

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **SSH key login anomalies and authorized_keys backdoors on Linux (sshd, FIM)** (`linux-ssh-key-auth-anomalies.json`): Use it on an sshd login alert, an authorized_keys change or an SSH key alert on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
