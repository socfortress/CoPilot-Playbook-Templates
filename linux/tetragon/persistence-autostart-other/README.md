# Persistence autostart other

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: autostart persistence (udev, MOTD, XDG autostart, rc.local, hooks)** (`linux-tetragon-autostart-persistence.json`): Use it on an alert for a udev rule with RUN+=, a script in /etc/update-motd.d, a desktop autostart entry, a change to /etc/rc.local or /etc/init.d, a systemd generator, or a git, package manager or network hook on a Linux host.
<!-- linux-attack-playbooks:end -->
