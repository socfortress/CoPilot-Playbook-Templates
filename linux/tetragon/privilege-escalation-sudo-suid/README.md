# Privilege escalation sudo suid

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: sudo and setuid privilege escalation (sudoers, chmod +s, linpeas)** (`linux-tetragon-sudo-suid-privilege-escalation.json`): Use it on a Tetragon alert for sudo enumeration or a sudoers change, a setuid bit or setuid capability set, a hunt for SUID binaries or an escalation script such as LinEnum or linpeas on a Linux host.
<!-- linux-attack-playbooks:end -->
