# Slapd abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **OpenLDAP slapd abuse: anonymous binds, password spray, hash dump, admin changes** (`linux-ldap-slapd-abuse.json`): Use it on an OpenLDAP (slapd) alert on a Linux host: anonymous binds, many failed binds (a password spray), a search of the whole directory or of the password hashes, or a change to an admin group or the rootDN's password.
<!-- linux-attack-playbooks:end -->
