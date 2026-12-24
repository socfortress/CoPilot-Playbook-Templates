# Syscheck ssh host keys

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh FIM: SSH host keys or sshd replaced (ssh_host keys, HostKey, sshd binary)** (`linux-wazuh-syscheck-ssh-host-keys.json`): Use it on a Wazuh file integrity alert for /etc/ssh/ssh_host_*_key, sshd_config or /usr/sbin/sshd, or rootcheck's trojaned sshd, on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
