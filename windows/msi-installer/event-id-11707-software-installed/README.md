# Event ID 11707 software installed

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **MsiInstaller 11707: remote access or tunnelling software installed outside IT** (`windows-msiinstaller-11707-software-install.json`): Use it on a Windows Installer alert (MsiInstaller 11707 or 1033, a product installed), above all one naming a remote access, RMM or tunnelling product: AnyDesk, ScreenConnect, TeamViewer, Atera, Splashtop, RustDesk, NetSupport, MeshCentral, Action1, ngrok, cloudflared, ZeroTier or Tailscale.
<!-- windows-attack-playbooks:end -->
