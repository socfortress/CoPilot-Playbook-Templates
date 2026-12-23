# Syscheck web root

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Wazuh file integrity: web shell or defacement in a Linux web root** (`linux-wazuh-syscheck-web-root.json`): Use it on a Wazuh file integrity (syscheck) alert for a script or page added or changed under /var/www, /srv/www, /usr/share/nginx/html, Tomcat's webapps or a public_html, or a web attack alert, on a Linux host without Tetragon.
<!-- linux-attack-playbooks:end -->
