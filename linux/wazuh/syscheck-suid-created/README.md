# Syscheck suid created

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh file integrity: new setuid or setgid files and capabilities on Linux** (`linux-wazuh-syscheck-suid-created.json`): Use it on a Wazuh file integrity (syscheck) alert for a file given the setuid or setgid bit, or on a setuid or setcap finding, on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
