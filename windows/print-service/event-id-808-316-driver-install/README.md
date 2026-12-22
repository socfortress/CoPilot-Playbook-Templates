# Event ID 808 316 driver install

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **PrintService 808, 316, 31017: PrintNightmare-style printer driver loading** (`windows-printservice-808-driver-install.json`): Use it on a PrintService alert (event 808, the spooler failed to load a plug-in module; 316, a printer driver added), an SMB client insecure guest logon alert (31017), or any PrintNightmare or printer driver install alert.
<!-- windows-attack-playbooks:end -->
