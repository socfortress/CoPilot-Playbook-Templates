# Event ID 3 network connection

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 3: LDAP reconnaissance burst from a workstation** (`windows-sysmon-3-ldap-recon-burst.json`): Use it on a Sysmon network connection alert (event 3) to a domain controller's LDAP, LDAPS or global catalog port from a process that isn't one of the directory's own clients: SharpHound, AdFind, ADExplorer, ldapsearch, PowerView.
- **Sysmon 3: LOLBins and script hosts on the network (certutil, mshta, PowerShell)** (`windows-sysmon-3-lolbin-network.json`): Use it on a Sysmon network connection alert (event 3) from rundll32, regsvr32, mshta, certutil, bitsadmin, PowerShell, wscript, cscript or MSBuild.
- **Sysmon 3: Office network callout (remote template, payload download)** (`windows-sysmon-3-office-network-callout.json`): Use it on a Sysmon network connection alert (event 3) from Word, Excel, PowerPoint, Access, Publisher, OneNote, Visio or Outlook.
- **Sysmon 3: SMB and NetBIOS to the internet (NTLM hash leak, exfiltration)** (`windows-sysmon-3-smb-to-internet.json`): Use it on a Sysmon network connection alert (event 3) to port 445 or 139 on a public address, or on a forced authentication or WebDAV alert.
- **Sysmon 3: Tor, I2P and anonymising proxy / VPN clients** (`windows-sysmon-3-tor-and-proxy-clients.json`): Use it on a Sysmon network connection alert (event 3) that points to Tor, I2P or an anti-censorship or personal proxy / VPN client (Psiphon, Ultrasurf, Lantern, Shadowsocks, V2Ray, Clash, a portable OpenVPN).
- **Sysmon 3: command and control beaconing** (`windows-sysmon-3-c2-beaconing.json`): Use it on a Sysmon network connection alert (event 3) from a process that isn't a web browser.
- **Sysmon 3: internal port scan and host discovery** (`windows-sysmon-3-internal-port-scan.json`): Use it on a Sysmon network connection alert (event 3) that points at a scan: one process reaching many internal hosts or ports, a network scanner, SharpHound.
- **Sysmon 3: lateral movement connections (SMB, WinRM, RPC, RDP)** (`windows-sysmon-3-lateral-movement-connections.json`): Use it on a Sysmon network connection alert (event 3) to SMB 445, RPC 135, RDP 3389 or WinRM 5985/5986 opened by this host.
- **Sysmon 3: reverse shells and frameworks on unusual ports** (`windows-sysmon-3-reverse-shell-ports.json`): Use it on a Sysmon network connection alert (event 3) to an uncommon port, above all one by cmd.exe, PowerShell, Python or netcat, or on 4444, 1337 or 8443.
- **Sysmon 3: tunnels and proxies (Tor, ngrok, cloudflared, SSH, chisel, frp)** (`windows-sysmon-3-tunnel-proxy.json`): Use it on a Sysmon network connection alert (event 3) that points to a tunnel or proxy: Tor's ports, ngrok, cloudflared, plink or ssh reverse tunnels, chisel, frp, gost or ligolo.
<!-- windows-attack-playbooks:end -->
