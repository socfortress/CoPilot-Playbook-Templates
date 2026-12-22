# Offensive tooling

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: offensive tools (hydra, gobuster, chisel, Impacket) on a Linux host** (`linux-tetragon-offensive-tooling.json`): Use it on a Tetragon alert for a password cracker or brute forcer, a web or directory scanner, a pivoting tool or an Impacket script such as psexec.py run on a Linux host.
<!-- linux-attack-playbooks:end -->
