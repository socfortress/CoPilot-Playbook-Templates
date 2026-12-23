# Event ID 1 hyperv shutdown before encryption

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: Hyper-V VMs stopped before ransomware encryption** (`windows-sysmon-1-hyperv-shutdown-before-encryption.json`): Use it on a Sysmon process creation alert (event 1) for Stop-VM, a Hyper-V service stopped or a VHDX file touched.
<!-- windows-attack-playbooks:end -->
