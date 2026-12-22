# Impact cryptomining

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: cryptominer (XMRig from /tmp, mining-pool connections, rivals killed)** (`linux-tetragon-cryptominer.json`): Use it on a Tetragon alert for a cryptominer, a CPU hog such as /usr/bin/yes, or a program run from /tmp or /dev/shm on a Linux server.
<!-- linux-attack-playbooks:end -->
