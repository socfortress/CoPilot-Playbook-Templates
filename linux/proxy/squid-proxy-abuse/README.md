# Squid proxy abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux Squid proxy: payloads from bare IPs, C2 check-ins, tunnels and uploads** (`linux-squid-proxy-abuse.json`): Use it on a Wazuh Squid alert (a worm or trojan URL, refused requests, bursts of denials or proxy authentication failures) or an alert about suspicious web traffic through a Squid proxy on a Linux host.
<!-- linux-attack-playbooks:end -->
