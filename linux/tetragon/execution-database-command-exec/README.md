# Execution database command exec

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: database server running commands (PostgreSQL, MySQL, Redis)** (`linux-tetragon-database-command-exec.json`): Use it on an alert about a Linux database server running commands: PostgreSQL, MySQL, MariaDB, Redis, MongoDB or SQL Server starting a shell, curl, wget, python or netcat (COPY FROM PROGRAM, a sys_exec UDF, a Redis module or CONFIG SET dir).
<!-- linux-attack-playbooks:end -->
