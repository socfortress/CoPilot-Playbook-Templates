# Mailbox permission abuse

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Exchange: mailbox permissions, impersonation and forwarding abuse** (`windows-exchange-mailbox-permission-abuse.json`): Use it on an alert for Exchange cmdlets that give access to mail: Add-MailboxPermission FullAccess, mailbox folder permissions, Send As, ApplicationImpersonation or Mailbox Import Export role assignments, mailbox exports, forwarding inbox rules or SMTP forwarding.
<!-- windows-attack-playbooks:end -->
