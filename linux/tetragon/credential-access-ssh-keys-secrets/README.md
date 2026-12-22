# Credential access ssh keys secrets

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: SSH key and credential theft (keys copied, cloud secrets, LaZagne)** (`linux-tetragon-ssh-key-and-credential-theft.json`): Use it on a Tetragon alert for SSH private keys found or copied, cloud credentials searched for (AWS, gcloud, Azure, Oracle Cloud, `.netrc`), Kubernetes secrets listed, history files grepped for passwords, LaZagne, or a sudo -S or sshpass brute force on a Linux host.
<!-- linux-attack-playbooks:end -->
