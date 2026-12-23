# Suspicious execve

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Suspicious commands on Linux without Tetragon (auditd execve, sudo, history)** (`linux-auditd-suspicious-execve.json`): Use it on an auditd alert on a Linux host without Tetragon: a command from a temporary folder, a reverse shell, a download piped into a shell, or a web server account running commands.
<!-- linux-attack-playbooks:end -->
