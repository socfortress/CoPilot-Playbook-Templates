# Execution package manager abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: package manager abuse (pip, npm, dpkg, rpm, untrusted repos)** (`linux-tetragon-package-manager-abuse.json`): Use it on an alert for a package installed from an untrusted source on a Linux host: pip, npm, gem or go installing from a staging folder or a bare IP address, dpkg or rpm installing a package from /tmp, a new apt or yum repository or key, signature checks turned off, or an install script (postinst,
<!-- linux-attack-playbooks:end -->
