# Impact disk wiper

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: destructive disk wiper (dd, shred, wipefs, rm -rf, backups deleted)** (`linux-tetragon-disk-wiper.json`): Use it on a Tetragon alert for dd from /dev/zero or /dev/urandom, a disk shredded or a partition table wiped, rm -rf of the root, a system or database folder, or backups deleted on a Linux host.
<!-- linux-attack-playbooks:end -->
