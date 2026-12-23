# Lateral movement ssh

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: SSH lateral movement (stolen keys, agent hijack, sshpass, port 22)** (`linux-tetragon-ssh-lateral-movement.json`): Use it on an alert for SSH lateral movement from a Linux host: a private key from a staging folder used with ssh -i, another user's ssh-agent socket hijacked, sshpass spraying a password, known_hosts read for targets or port 22 swept.
<!-- linux-attack-playbooks:end -->
