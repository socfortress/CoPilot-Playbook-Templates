# Privilege escalation capabilities

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: Linux capabilities abuse (setcap cap_setuid, capsh, setuid(0))** (`linux-tetragon-capabilities-abuse.json`): Use it on a Tetragon or sudo alert for setcap giving cap_setuid or another dangerous capability to a program, or for a capabilities hunt with getcap or capsh, on a Linux host.
<!-- linux-attack-playbooks:end -->
