# windows/sysmon/event-id-22-dns-query

Sysmon event ID 22 (DNS query): lookups of suspicious or newly seen domains by a process.

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 22: DNS queries to known-bad domains** (`windows-sysmon-22-malicious-domain.json`): Use it on a Sysmon DNS query alert (event 22), above all one naming a domain a threat feed or a rule calls bad.
- **Sysmon 22: DNS tunnelling and DGA** (`windows-sysmon-22-dns-tunneling-dga.json`): Use it on a Sysmon DNS query alert (event 22), or any alert about DNS tunnelling, a DGA or DNS exfiltration.
- **Sysmon 22: exfil, paste and tunnel service lookups (MEGA, Pastebin, ngrok)** (`windows-sysmon-22-exfil-tunnel-services.json`): Use it on a Sysmon DNS query alert (event 22) for a file-sharing, paste or tunnelling service: transfer.sh, file.io, gofile, MEGA, anonfiles, Pastebin, the Telegram Bot API, webhook.site, ngrok, trycloudflare, serveo.
- **Sysmon 22: public IP and geolocation lookups (ipify, ifconfig.me, ip-api)** (`windows-sysmon-22-ip-lookup-services.json`): Use it on a Sysmon DNS query alert (event 22) for a public IP or geolocation lookup service: ipify, ifconfig.me, icanhazip, ip-api, checkip, myexternalip, ipinfo, ip.sb, geoplugin, freegeoip.
<!-- windows-attack-playbooks:end -->
