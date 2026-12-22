# Rootkit kernel module ld preload

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: kernel and user-space rootkit (insmod, ld.so.preload, process hiding)** (`linux-tetragon-kernel-rootkit.json`): Use it on a Tetragon alert for a kernel module loaded with insmod or modprobe, a write to /etc/ld.so.preload or an LD_PRELOAD hijack, or a process hidden by a mount over /proc or renamed with prctl on a Linux host.
<!-- linux-attack-playbooks:end -->
