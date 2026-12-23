# Syscheck persistence files

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh file integrity: Linux persistence files changed (cron, systemd, rc)** (`linux-wazuh-syscheck-persistence-files.json`): Use it on a Wazuh file integrity (syscheck) or crontab alert for /etc/crontab, /etc/cron.*, /var/spool/cron, a systemd unit or drop-in, /etc/init.d, /etc/rc.local, /etc/profile.d, /etc/ld.so.conf.d or /etc/update-motd.d on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
