# Credential access cloud metadata

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: cloud credentials stolen from the instance metadata service** (`linux-tetragon-cloud-metadata-theft.json`): Use it on an alert for a process reaching the cloud instance metadata service (169.254.169.254, metadata.google.internal, the ECS credentials endpoint) or for an offensive cloud tool such as Stratus Red Team on a Linux host.
<!-- linux-attack-playbooks:end -->
