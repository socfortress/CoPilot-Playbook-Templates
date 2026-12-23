# Ftp mail bruteforce

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **FTP and mail brute force (vsftpd, proftpd, Postfix SASL, Dovecot, Courier)** (`linux-ftp-mail-bruteforce.json`): Use it on an FTP or mail brute-force or password-spray alert on a Linux host without Tetragon (vsftpd, proftpd or pure-ftpd failed logins, Postfix SASL, Dovecot or Courier authentication failures).
<!-- linux-attack-playbooks:end -->
