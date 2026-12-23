# Zone transfer

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux DNS server abuse: zone transfers, dynamic updates, zone files changed** (`linux-dns-zone-transfer.json`): Use it on an alert about a Linux BIND, Unbound or dnsmasq server: a zone transfer (AXFR or IXFR) refused or served, a dynamic update (nsupdate) from an unknown client, or a zone file changed.
<!-- linux-attack-playbooks:end -->
