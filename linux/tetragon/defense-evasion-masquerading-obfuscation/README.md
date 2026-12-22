# Defense evasion masquerading obfuscation

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: masquerading and obfuscation (copied shells, hidden folders, padding)** (`linux-tetragon-masquerading-and-obfuscation.json`): Use it on a Tetragon alert for a system shell copied to /tmp under a new name, a program run from a hidden folder or one named with three dots, a packed or padded binary, a payload compiled on the host, or a base64 decode chain on a Linux host.
<!-- linux-attack-playbooks:end -->
