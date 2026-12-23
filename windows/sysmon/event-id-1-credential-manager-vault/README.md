# Event ID 1 credential manager vault

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: Windows Credential Manager and vault theft** (`windows-sysmon-1-credential-manager-vault.json`): Use it on a Sysmon process creation alert (event 1) that names vaultcmd, cmdkey, runas /savecred, the key manager dialog (keymgr.dll KRShowKeyMgr), the Credentials or Protect folders, or a Credential Manager dumping tool (SharpDPAPI, Seatbelt, LaZagne, Mimikatz vault::cred).
<!-- windows-attack-playbooks:end -->
