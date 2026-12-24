# Tmux screen hijack

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Hijacked tmux or screen session on Linux (sudo, auditd, history)** (`linux-tmux-screen-hijack.json`): Use it on an alert for a tmux or screen session hijacked on a Linux host: another user's socket attached, screen's user/ form, a socket made world-writable, or a session read or keyed by a script.
<!-- linux-attack-playbooks:end -->
