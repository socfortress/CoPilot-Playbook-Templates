# Exfiltration tunneling

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: tunnels and exfiltration (cloudflared, ngrok, Tor, uploads, DNS)** (`linux-tetragon-tunneling-and-exfiltration.json`): Use it on a Tetragon alert for a protocol tunnel (cloudflared, VS Code or Dev Tunnels), Tor or a proxy, data archived, encrypted or split before leaving, or data sent out with curl, wget --post-file, file.io, a Python HTTP server or DNS lookups on a Linux host.
<!-- linux-attack-playbooks:end -->
