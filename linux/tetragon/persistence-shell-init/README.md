# Persistence shell init

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: persistence in shell start-up files (.bashrc, /etc/profile, traps)** (`linux-tetragon-shell-init-persistence.json`): Use it on a Tetragon or auditd alert for a bash trap on EXIT or Ctrl+C, a change to a user's .bashrc, .bash_profile or .profile, or a write into /etc/profile, /etc/profile.d or /etc/bash.bashrc on a Linux host.
<!-- linux-attack-playbooks:end -->
