# Account changes

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux accounts and groups changed (useradd, usermod, passwd, sudo, FIM)** (`linux-auth-account-changes.json`): Use it on a Wazuh alert for a new user or group, a user's information or password changed, or an account added to a privileged group on a Linux host, Tetragon or not.
<!-- linux-attack-playbooks:end -->
