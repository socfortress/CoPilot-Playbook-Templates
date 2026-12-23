# Backup destruction

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: backups destroyed (restic, borg, rm -rf, snapshots, backup jobs stopped)** (`linux-backup-destruction.json`): Use it on a Wazuh alert for backups destroyed on a Linux host: restic forget or key remove, borg delete, rm -rf of a backup folder or mounted backup target, LVM, ZFS or btrfs snapshots deleted, or backup timers and cron jobs disabled.
<!-- linux-attack-playbooks:end -->
