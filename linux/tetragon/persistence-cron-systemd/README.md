# Persistence cron systemd

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: scheduled persistence (cron, systemd timers and services, at jobs)** (`linux-tetragon-cron-systemd-persistence.json`): Use it on a Tetragon alert for a crontab changed, a file written into /etc/cron.d, /etc/cron.* or /var/spool/cron, a systemd service or timer created or enabled, a systemd-run transient timer, a payload run from a timer, or an at job on a Linux host.
<!-- linux-attack-playbooks:end -->
