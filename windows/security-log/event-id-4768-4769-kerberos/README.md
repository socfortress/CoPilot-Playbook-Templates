# Event ID 4768 4769 kerberos

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4768: AS-REP roasting (TGTs without pre-authentication)** (`windows-security-4768-asrep-roasting.json`): Use it on a Kerberos TGT request alert (Security 4768) without pre-authentication, an AS-REP roasting rule, or a roasting tool alert (Rubeus asreproast, GetNPUsers).
- **Security 4769: Kerberoasting (RC4 service tickets for many SPNs)** (`windows-security-4769-kerberoasting.json`): Use it on a Kerberos service ticket alert (Security 4769) with RC4 encryption on a domain controller, or on an alert naming Rubeus, Invoke-Kerberoast or GetUserSPNs on a workstation.
<!-- windows-attack-playbooks:end -->
