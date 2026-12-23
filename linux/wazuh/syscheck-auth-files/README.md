# Syscheck auth files

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh FIM: authentication and access files changed (passwd, sudoers, PAM, SSH)** (`linux-wazuh-syscheck-auth-files.json`): Use it on a Wazuh file integrity alert for /etc/passwd, /etc/shadow, /etc/group, sudoers, /etc/pam.d, sshd_config or an authorized_keys file, or a new account, on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
