# Syscheck web server config

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh FIM: web server config tampered with (nginx, Apache, Caddy)** (`linux-wazuh-syscheck-web-server-config.json`): Use it on a Wazuh file integrity alert for nginx's, Apache's, Caddy's or lighttpd's configuration, a web server module or a `.htaccess` in a web root, on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
