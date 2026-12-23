# Sudo su abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Unusual sudo or su elevation to root on Linux (auth.log, sudo and PAM)** (`linux-auth-sudo-su-abuse.json`): Use it on a sudo, su or PAM alert on a Linux host without Tetragon: a service account using sudo, an unauthorized sudo, failed su passwords or a root shell.
<!-- linux-attack-playbooks:end -->
