# Download and execute

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: download and execute (curl or wget to a shell, payloads run from /tmp)** (`linux-tetragon-download-and-execute.json`): Use it on a Tetragon alert for curl or wget piped to a shell, a base64 payload piped to a shell, a payload run from /tmp, /dev/shm or /var/tmp, or a Python downloader on a Linux host.
<!-- linux-attack-playbooks:end -->
