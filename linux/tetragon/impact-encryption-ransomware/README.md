# Impact encryption ransomware

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: ransomware (files encrypted with gpg or openssl, data wiped, reboot)** (`linux-tetragon-data-encryption-ransomware.json`): Use it on a Tetragon alert for file encryption with gpg, openssl, ccencrypt or a password-protected 7z, a disk or log overwritten with dd or shred, or a reboot or shutdown on a Linux host.
<!-- linux-attack-playbooks:end -->
