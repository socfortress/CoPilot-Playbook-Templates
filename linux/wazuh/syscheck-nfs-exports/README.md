# Syscheck nfs exports

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh FIM: NFS exports opened up (/etc/exports, exportfs, mounts)** (`linux-wazuh-syscheck-nfs-exports.json`): Use it on a Wazuh file integrity alert for /etc/exports or /etc/exports.d, or an NFS export or mount alert, on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
