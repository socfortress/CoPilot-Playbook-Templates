# Event ID 59 60 bits jobs

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **BITS-Client 59/60: BITS jobs abused to download or persist** (`windows-bits-59-bits-jobs.json`): Use it on a BITS transfer alert (BITS-Client event 59 or 60), or on a bitsadmin or Start-BitsTransfer alert.
<!-- windows-attack-playbooks:end -->
