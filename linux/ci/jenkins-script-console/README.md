# Jenkins script console

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux Jenkins: script console Groovy, credential theft and job abuse** (`linux-jenkins-script-console.json`): Use it on an alert about a Jenkins controller's script console (POST /script or /scriptText), its CLI, the checkScript exploit, new jobs or credentials read on a Linux host.
<!-- linux-attack-playbooks:end -->
