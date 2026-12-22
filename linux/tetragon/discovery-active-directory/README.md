# Discovery active directory

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: Active Directory recon and Kerberos attacks from a Linux host** (`linux-tetragon-ad-recon-from-linux.json`): Use it on a Tetragon alert for ldapsearch or ldapdomaindump against a domain, an LDAP account added from a Linux host, or Impacket, BloodHound's Python collector, NetExec or CrackMapExec run on it.
<!-- linux-attack-playbooks:end -->
