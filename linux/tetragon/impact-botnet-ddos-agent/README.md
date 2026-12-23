# Impact botnet ddos agent

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: botnet and DDoS agent (Mirai, Gafgyt, XorDDoS, Kaiji)** (`linux-tetragon-botnet-ddos-agent.json`): Use it on a Tetragon alert for busybox or a downloader fetching files into /tmp, a program run from a staging folder, rival processes killed, a flooder or a telnet scan started from a Linux host.
<!-- linux-attack-playbooks:end -->
