# Persistence accounts pam backdoor

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: rogue accounts and PAM backdoors (UID 0 users, PAM changes, SSH keys)** (`linux-tetragon-account-and-pam-backdoor.json`): Use it on a Tetragon or Wazuh alert for a user created with useradd (UID 0, GID 0, a preset password hash, through sudo), a password changed, PAM configuration changed, a PAM module compiled or loaded from a temp folder, pam_succeed_if, SSH authorized_keys read or written, or a login shell changed o
<!-- linux-attack-playbooks:end -->
