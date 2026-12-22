# Discovery burst

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: hands-on-keyboard discovery burst on a Linux host** (`linux-tetragon-discovery-burst.json`): Use it on a Tetragon discovery alert on a Linux host (whoami, id, uname, /etc/passwd or sudoers reads, netstat, ss, ps, arp, ip neigh or route, lastlog, lsof, dmidecode, virtualization checks, nmap or /dev/tcp port scans, security software enumeration).
<!-- linux-attack-playbooks:end -->
