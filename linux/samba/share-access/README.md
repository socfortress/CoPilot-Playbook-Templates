# Share access

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Samba share abuse: mass file access, admin shares, ransomware over SMB** (`linux-samba-share-access.json`): Use it on a Samba alert on a Linux file server (a denied connection or action, failed SMB logins, mass file changes in the shares, ransomware over SMB).
<!-- linux-attack-playbooks:end -->
