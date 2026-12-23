# Event ID 4688 dnsadmins plugin dll

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4688: DnsAdmins DNS server plug-in DLL (dnscmd serverlevelplugindll)** (`windows-security-4688-dnsadmins-plugin-dll.json`): Use it on an alert for dnscmd /config /serverlevelplugindll, a ServerLevelPluginDll registry write, or dns.exe loading an odd DLL on a domain controller.
<!-- windows-attack-playbooks:end -->
