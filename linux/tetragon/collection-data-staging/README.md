# Collection data staging

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: data staged for theft (archives into /tmp, database dumps, split)** (`linux-tetragon-data-staging.json`): Use it on a Tetragon alert for archiving with tar, zip, 7z or gzip, a password-protected zip, a split, or a database dump on a Linux host.
<!-- linux-attack-playbooks:end -->
