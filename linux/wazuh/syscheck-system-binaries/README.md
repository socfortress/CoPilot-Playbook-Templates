# Syscheck system binaries

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh file integrity: Linux system binaries replaced (trojaned tools, ld.so)** (`linux-wazuh-syscheck-system-binaries.json`): Use it on a Wazuh file integrity (syscheck) or rootcheck alert for a file changed, added or deleted under /bin, /sbin, /usr/bin, /usr/sbin or the library folders of a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
