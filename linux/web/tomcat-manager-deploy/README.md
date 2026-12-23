# Tomcat manager deploy

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: Apache Tomcat Manager abused to deploy code (WAR upload, JSP web shell)** (`linux-tomcat-manager-deploy.json`): Use it on an alert about Apache Tomcat's Manager on a Linux host: a WAR uploaded through /manager/html or deployed through /manager/text, a burst of refused Manager logins, or files added under webapps.
<!-- linux-attack-playbooks:end -->
