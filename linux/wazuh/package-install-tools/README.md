# Package install tools

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: attack tools or remote access software installed (dpkg, yum, sudo)** (`linux-package-install-tools.json`): Use it on a Wazuh alert for a package installed on a Linux host without Tetragon, when the package is an attack tool (nmap, masscan, john, hashcat, hydra, proxychains, tor, impacket) or remote access software (AnyDesk, TeamViewer, RustDesk, ngrok).
<!-- linux-attack-playbooks:end -->
