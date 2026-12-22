# Event ID 2003 1006 usb storage

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **USB storage connected: mass copy or autorun execution** (`windows-usb-storage-mass-copy.json`): Use it on a USB device alert (DriverFrameworks-UserMode 2003, Partition 1006, Kernel-PnP 400 or Security 6416), above all one for a USB stick or disk.
<!-- windows-attack-playbooks:end -->
