# Access log attacks

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux web server: SQL injection, traversal, Log4Shell and scans in access logs** (`linux-web-access-attacks.json`): Use it on a Wazuh web access log alert (SQL injection, a common web attack, a web attack answered with 200, Shellshock, Log4Shell, a scanner's burst of errors) on a Linux web server without Tetragon.
<!-- linux-attack-playbooks:end -->
