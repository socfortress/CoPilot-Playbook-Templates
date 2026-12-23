# Auth bruteforce

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Database login brute force (MySQL, MariaDB, PostgreSQL, MongoDB, Redis)** (`linux-database-auth-bruteforce.json`): Use it on a database authentication failure or brute-force alert on a Linux host (MySQL or MariaDB access denied, PostgreSQL password authentication failed, MongoDB failed or multiple authentication failures, the Percona or McAfee MySQL audit plugins).
<!-- linux-attack-playbooks:end -->
