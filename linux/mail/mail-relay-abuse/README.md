# Mail relay abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux mail server abused to send spam (Postfix, Exim, Sendmail)** (`linux-mail-relay-abuse.json`): Use it on a Postfix, Sendmail or Exim alert for relay attempts, SMTP AUTH failures or spam on a Linux mail server, or when a server's address is reported as sending spam.
<!-- linux-attack-playbooks:end -->
