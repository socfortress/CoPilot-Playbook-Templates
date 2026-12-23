# Webmin cpanel abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: Webmin or cPanel hosting panel abused (logins, commands, spawned shells)** (`linux-webmin-cpanel-abuse.json`): Use it on an alert about Webmin, Usermin, cPanel or WHM on a Linux server: failed or root logins to the panel, a known Webmin exploit, the panel running commands, editing cron or users, or creating resellers or API tokens.
<!-- linux-attack-playbooks:end -->
