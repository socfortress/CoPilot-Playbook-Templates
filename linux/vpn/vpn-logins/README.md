# Vpn logins

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **VPN logins: brute force, service accounts, shared accounts (OpenVPN, strongSwan)** (`linux-vpn-logins.json`): Use it on a VPN login alert (OpenVPN, strongSwan, WireGuard, FreeRADIUS or ocserv) on a Linux VPN server: a login after failures, a service or default account logging in, concurrent or shared use, a new or impossible location.
<!-- linux-attack-playbooks:end -->
