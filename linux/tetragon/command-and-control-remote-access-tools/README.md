# Command and control remote access tools

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: remote access tools (AnyDesk, TeamViewer, RustDesk, VNC, xrdp)** (`linux-tetragon-remote-access-tools.json`): Use it on an alert for a remote access tool installed or started on a Linux host (AnyDesk, TeamViewer, RustDesk, Splashtop, MeshCentral, ScreenConnect, x11vnc, VNC or xrdp).
<!-- linux-attack-playbooks:end -->
