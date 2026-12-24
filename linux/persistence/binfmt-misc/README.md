# Binfmt misc

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux binfmt_misc handler persistence (register, binfmt.d, C flag)** (`linux-binfmt-misc-persistence.json`): Use it on an alert for a write to /proc/sys/fs/binfmt_misc/register, a file changed in /etc/binfmt.d or /usr/lib/binfmt.d, or update-binfmts on a Linux host.
<!-- linux-attack-playbooks:end -->
