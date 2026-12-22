# Compromise after bruteforce

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **SSH account takeover after brute force (sshd, PAM and Tetragon)** (`linux-ssh-compromise.json`): Use it on an sshd or PAM brute-force alert, a success after failures, or SSH credential stuffing on a Linux host.
<!-- linux-attack-playbooks:end -->
