# Persistence web shell

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: web shell on a Linux web server (Apache, nginx, PHP, Tomcat)** (`linux-tetragon-web-shell.json`): Use it on an alert about a Linux web server running commands: Apache, nginx, lighttpd, PHP-FPM, Tomcat or Node.js starting a shell, id, whoami, wget or netcat, or a script written into its web root.
<!-- linux-attack-playbooks:end -->
