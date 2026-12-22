# Reverse shell

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: reverse shell or interactive shell upgrade on a Linux host** (`linux-tetragon-reverse-shell.json`): Use it on a Tetragon alert for a reverse or bind shell on a Linux host (bash /dev/tcp, netcat -e, socat exec, a mkfifo pipe, a Python, Perl, PHP or Ruby socket one-liner, pty.spawn, awk or busybox shells, an ICMP shell).
<!-- linux-attack-playbooks:end -->
