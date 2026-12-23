# Collection remote share mount

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: remote file share mounted or pulled (cifs, nfs, sshfs, smbclient)** (`linux-tetragon-remote-share-mount.json`): Use it on a Tetragon alert for another host's file share mounted, listed or copied from a Linux host.
<!-- linux-attack-playbooks:end -->
