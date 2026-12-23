# Persistence sshd config

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: sshd configured as a backdoor (sshd_config tampering, a second sshd)** (`linux-tetragon-sshd-config-tampering.json`): Use it on an alert for a change to /etc/ssh/sshd_config or sshd_config.d (PermitRootLogin, PermitEmptyPasswords, AuthorizedKeysCommand, AuthorizedKeysFile, a second Port) or a second sshd started with -f or -p on a Linux host.
<!-- linux-attack-playbooks:end -->
