# Defense evasion impair defenses

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: security controls switched off (firewall, SELinux, EDR, audit agents)** (`linux-tetragon-defense-impairment.json`): Use it on a Tetragon alert for ufw disabled, iptables flushed, SELinux set to permissive, an EDR, audit or logging agent stopped (falcon-sensor, cbdaemon, the Wazuh agent, auditd), security software enumerated or services killed in bulk on a Linux host.
<!-- linux-attack-playbooks:end -->
