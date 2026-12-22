# windows/sysmon/event-id-11-file-create

Sysmon event ID 11 (file created): droppers, files written to startup or temp folders, ransom notes.

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 11: Office template, start-up folder and add-in persistence** (`windows-sysmon-11-office-template-persistence.json`): Use it on a Sysmon file creation alert (event 11) for Normal.dotm, PERSONAL.XLSB, a file in Excel's XLSTART or Word's STARTUP folder, an add-in in the AddIns folder or Outlook's VbaProject.OTM, above all one written by a process other than Office.
- **Sysmon 11: credential dump files (ntds.dit, hives, LSASS dumps, kirbi tickets)** (`windows-sysmon-11-credential-dump-files.json`): Use it on a Sysmon file creation alert (event 11) for a credential dump written to disk: an ntds.dit or a SAM / SECURITY / SYSTEM hive copy, an LSASS memory dump, exported Kerberos tickets (.kirbi, .ccache) or a dumping tool's log.
- **Sysmon 11: executable or script dropped by Office, an archive or a download tool** (`windows-sysmon-11-executable-dropped.json`): Use it on a Sysmon file creation alert (event 11) for an executable or a script written into a user, Temp, Public, ProgramData or AppData folder.
- **Sysmon 11: mass file encryption (documents rewritten under a new extension)** (`windows-sysmon-11-mass-file-encryption.json`): Use it on a Sysmon file creation alert (event 11) for many files written with a new or random extension, the sign of ransomware encrypting.
- **Sysmon 11: persistence through a PowerShell profile** (`windows-sysmon-11-powershell-profile-persistence.json`): Use it on a Sysmon file creation alert (event 11) for a PowerShell profile (profile.ps1, Microsoft.PowerShell_profile.ps1) in a user's Documents or in System32 WindowsPowerShell, or any alert about a modified PowerShell profile.
- **Sysmon 11: persistence through a Startup folder** (`windows-sysmon-11-startup-folder-persistence.json`): Use it on a Sysmon file creation alert (event 11) for a file in a Startup folder, or a Wazuh alert about a file copied to the Windows start-up folder.
- **Sysmon 11: phishing payload containers (ISO, LNK, HTA, JS, OneNote, CHM)** (`windows-sysmon-11-phishing-container-files.json`): Use it on a Sysmon file create alert (event 11) for a disk image, shortcut, HTML application, script, OneNote or CHM file written by a mail client, a browser or an archive tool.
- **Sysmon 11: ransom notes and files encrypted (ransomware at work)** (`windows-sysmon-11-ransomware-notes.json`): Use it on a Sysmon file creation alert (event 11) for a ransom note or a file with a ransomware extension.
- **Sysmon 11: script payload dropped in a user folder** (`windows-sysmon-11-script-dropped-in-temp.json`): Use it on a Sysmon file create alert (event 11) for a script or shortcut (.js, .vbs, .hta, .wsf, .ps1, .bat, .lnk) written into Temp, Downloads, AppData or Public.
- **Sysmon 11: web shell page written (IIS, Exchange, Tomcat, PHP)** (`windows-sysmon-11-webshell-file-written.json`): Use it on a Sysmon file creation alert (event 11) for a server-side page (.aspx, .asmx, .ashx, .asp, .jsp, .php) written into inetpub, Exchange's FrontEnd\HttpProxy (owa\auth), aspnet_client or Tomcat's webapps.
<!-- windows-attack-playbooks:end -->
