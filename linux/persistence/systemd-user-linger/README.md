# Systemd user linger

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: per-user systemd units and lingering (systemctl --user, enable-linger)** (`linux-systemd-user-linger.json`): Use it on an alert about a systemd user unit or timer, `systemctl --user`, `loginctl enable-linger` or a file changed in `~/.config/systemd/user` on a Linux host.
<!-- linux-attack-playbooks:end -->
