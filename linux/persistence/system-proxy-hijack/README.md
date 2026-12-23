# System proxy hijack

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh file integrity and sudo: Linux system proxy hijacked** (`linux-system-proxy-hijack.json`): Use it on a Wazuh file integrity (syscheck) or sudo alert for a proxy set in /etc/environment, a profile script, apt, dnf or yum, pip, git, wget, curl, npm, a systemd drop-in or Docker's configuration on a Linux host.
<!-- linux-attack-playbooks:end -->
