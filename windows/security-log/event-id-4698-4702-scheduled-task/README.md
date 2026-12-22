# Event ID 4698 4702 scheduled task

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4698/4702: scheduled task created or updated with a suspicious action** (`windows-security-4698-scheduled-task.json`): Use it on a scheduled task alert from the Security log (4698 created, 4702 updated) or the Task Scheduler log (106, 140, 200).
<!-- windows-attack-playbooks:end -->
