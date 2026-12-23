# Event ID 1 email collection

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: email collection (MailSniper, mailbox export, Outlook COM, PST theft)** (`windows-sysmon-1-email-collection.json`): Use it on a Sysmon process creation alert (event 1) for email collection: MailSniper, New-MailboxExportRequest or Search-Mailbox, EWS or Graph mail scripts, Outlook COM from PowerShell, OST or PST files copied, or ruler.
<!-- windows-attack-playbooks:end -->
