# Defense evasion log tampering

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: covering tracks (shell history wiped, logs deleted, logging stopped)** (`linux-tetragon-log-and-history-tampering.json`): Use it on a Tetragon alert for shell history removed, emptied or switched off, system logs deleted, truncated or shredded, logging or auditing stopped or reconfigured, or timestomping with touch on a Linux host.
<!-- linux-attack-playbooks:end -->
