# Dns tunneling

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux DNS tunneling: long labels, TXT and NULL bursts, callback domains** (`linux-dns-tunneling.json`): Use it on a Wazuh alert about a Linux resolver's or host's DNS lookups without Tetragon: very long or encoded subdomains, bursts of TXT or NULL queries, lookups of out-of-band callback or dynamic DNS domains, or a DNS tunneling tool such as iodine or dnscat2.
<!-- linux-attack-playbooks:end -->
