# Time tampering

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: system time changed or NTP disabled to hide activity** (`linux-time-tampering.json`): Use it on a Wazuh alert for the system clock set by hand or time synchronisation switched off on a Linux host: date -s, timedatectl set-time or set-ntp false, hwclock --set, chronyd, ntpd or systemd-timesyncd stopped or disabled, or an auditd clock-change record.
<!-- linux-attack-playbooks:end -->
