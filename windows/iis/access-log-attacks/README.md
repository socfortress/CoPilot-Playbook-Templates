# Access log attacks

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **IIS W3C: web attacks, Exchange exploits and web shells in IIS logs** (`windows-iis-access-log-attacks.json`): Use it on an IIS web attack alert (Wazuh's SQL injection, common web attack, web attack returned 200, or a ProxyShell or ProxyLogon alert) on a Windows web or Exchange server.
<!-- windows-attack-playbooks:end -->
