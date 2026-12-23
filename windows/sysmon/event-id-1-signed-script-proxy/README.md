# Event ID 1 signed script proxy

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: signed Microsoft scripts used to run code (SyncAppv, pubprn, winrm)** (`windows-sysmon-1-signed-script-proxy.json`): Use it on a Sysmon process creation alert (event 1) for SyncAppvPublishingServer, pubprn.vbs, winrm.vbs, manage-bde.wsf, CL_Invocation.ps1 or Windows Script Host running a file that isn't a script.
<!-- windows-attack-playbooks:end -->
