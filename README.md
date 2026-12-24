# CoPilot Playbook Templates

Playbook templates for [SOCFortress CoPilot](https://github.com/socfortress/CoPilot)'s **Playbooks** (Respond → Playbooks).
CoPilot reads this repo and offers every template here in its **Library**, to every customer, beside the templates built into
CoPilot. A template here with the same `slug` as a built-in one replaces it, so a template can be fixed or improved without a
CoPilot release.

A customer can also have **their own template repo**, laid out the same way: an admin sets it in CoPilot (Library →
Template repos), and its templates are offered only to people who can see that customer.

## Layout

One template per file, `<slug>.json`, in the folder of what it responds to:

```
windows/
  sysmon/
    event-id-1-process-creation/       process creation (PowerShell, LOLBins, RMM tools, documents, ransomware precursors)
    event-id-3-network-connection/     outbound connections
    event-id-7-image-load/             DLL loads
    event-id-8-create-remote-thread/   remote thread creation
    event-id-10-process-access/        process access (LSASS)
    event-id-11-file-create/           file creation
    event-id-12-13-14-registry/        registry changes (Run keys, services)
    event-id-15-file-stream/           alternate data streams
    event-id-22-dns-query/             DNS queries
    event-id-23-26-file-delete/        file deletion
  security-log/
    event-id-4624-logon/               logons (lateral movement)
    event-id-4625-failed-logon/        failed logons (brute force)
    event-id-4720-4732-account-changes/ account and group changes
    event-id-1102-log-cleared/         audit log cleared, AV tampering
  wazuh-fim/  velociraptor/  response/
linux/        authentication/  process/  persistence/  triage/  wazuh-fim/  wazuh-rootcheck/
macos/
edr/          crowdstrike/  microsoft-defender/  sentinelone/  carbon-black/  huntress/  sophos/  bitdefender/
identity/     office365/  duo/  uba/  beyondtrust/
email/        phishing/  office365/  mimecast/
firewalls/
network/      ids/  ndr/  internal/
waf/
cloud/        aws/  azure/
shuffle/      notifications/  enrichment/  response/      (through the customer's Shuffle)
general/      triage/  enrichment/  endpoint/             (any alert)
examples/                                                  (patterns: branches, joins, sub-playbooks, gated containment)
```

CoPilot shows a template's folder in the Library. Any folder works; keep to these so templates are easy to find. A folder
with no template yet holds a `README.md` saying what belongs there.

## The file format

```json
{
  "schema_version": 1,
  "slug": "windows-credential-access-lsass",
  "name": "Credential access (LSASS) on a Windows host",
  "description": "What it does, and when to use it.",
  "tags": ["endpoint", "response", "scenario:windows"],
  "graph": {
    "nodes": [
      {"id": "lsass_access", "type": "velociraptor_collect", "position": {"x": 480, "y": 60},
       "inputs": {"hostname": {"entity": "host"},
                  "artifact_name": "Windows.EventLogs.Evtx",
                  "parameters": "{\"env\": [{\"key\": \"ChannelRegex\", \"value\": \"Sysmon\"}, {\"key\": \"IDRegex\", \"value\": \"^10$\"}]}"}}
    ],
    "edges": []
  }
}
```

- `slug`: lower-case letters, digits and dashes, unique in the repo (a second file with the same slug is skipped).
- `graph`: exactly what CoPilot stores for a saved playbook. Each input holds a typed value (a string, e.g. a Velociraptor
  artifact's prefilled `parameters`), the alert's value (`{"entity": "host"}`), or an earlier block's output
  (`{"node": "collect_pslist_1", "path": "results"}`).
- `needs_entities` (optional): `user` and/or `cve`, values an alert can't fill that the analyst types in before running it.
  CoPilot works out the rest from the blocks (whether it needs Shuffle, and which Shuffle apps).
- `detections` (optional): the alerts this playbook is about, for a playbook built for one attack:
  `{"alert_titles": ["\\bmimikatz\\b"], "event_ids": ["1"]}`. CoPilot then suggests it only on alerts whose title matches one
  of `alert_titles` (regular expressions, upper and lower case alike), first among the templates that fit; `event_ids` puts
  the one the title's event ID names first. Without it, a template is suggested by the alert's host, values and vendor.
  A rule must be bounded: write `.{0,64}?` and `\\w{0,16}`, never `*` or `+`. At most 40 rules of 400 characters.
- `tags`: `scenario:<windows|linux|edr|network|email-identity|general|other>` decides the Library group a template is listed
  in; `vendor:<name>` lets CoPilot suggest it for that vendor's alerts.
- [`schema/template.schema.json`](schema/template.schema.json) is the JSON Schema of the top level.

CoPilot checks every file exactly as it checks a saved playbook (only the blocks CoPilot has, its rules on data from
endpoints, its artifact rules). A file that fails is **skipped**, never offered, and listed with the reason in CoPilot
(Library → Template repos). A template is data only: it can never add a block type or run code.

## Adding a template

1. Build and test the playbook in CoPilot (Respond → Playbooks), against a real alert.
2. **Save ▾ → Export JSON.** CoPilot checks it and downloads `<slug>.json`. The export removes everything that belongs to one
   deployment or one customer: customer codes and agent host names written into a value, people (an assignee), Shuffle ids,
   saved playbooks named as sub-playbooks, a host typed in place of the alert's, secret-looking values, and the canvas
   metadata. It says what it removed.
3. Put the file in the right folder, and open a pull request.
4. Once merged, CoPilot picks it up within the hour, or at once with **Library → Template repos → Read again** (admin).

Sub-playbook blocks may name only templates (`"playbook": "template:<slug>"`), never a saved playbook of one deployment.

<!-- windows-attack-playbooks:start -->
## Windows attack playbooks

217 playbooks, one per attack as a Windows event ID reveals it:

- [`windows/application/event-id-1000-crash-exploitation`](windows/application/event-id-1000-crash-exploitation/): Application 1000: crashes that point at exploitation
- [`windows/applocker/event-id-8004-execution-blocked`](windows/applocker/event-id-8004-execution-blocked/): AppLocker 8004: blocked execution, bypasses and what got through
- [`windows/bits-client/event-id-59-60-bits-jobs`](windows/bits-client/event-id-59-60-bits-jobs/): BITS-Client 59/60: BITS jobs abused to download or persist
- [`windows/code-integrity/event-id-3077-image-blocked`](windows/code-integrity/event-id-3077-image-blocked/): Code Integrity 3077: blocked driver (BYOVD) and protected process tampering
- [`windows/defender/event-id-1015-behavior-detected`](windows/defender/event-id-1015-behavior-detected/): Defender 1015: behaviour detection of injection, credential theft or ransomware
- [`windows/defender/event-id-1116-1117-detection`](windows/defender/event-id-1116-1117-detection/): Defender 1116/1117: malware detected, and whether it is still active
- [`windows/defender/event-id-1116-1117-detections`](windows/defender/event-id-1116-1117-detections/): Defender 1117/1118/1119: remediation failed, is the threat still active
- [`windows/defender/event-id-1121-1122-asr`](windows/defender/event-id-1121-1122-asr/): Defender 1121/1122: Attack Surface Reduction block, real payload or noise
- [`windows/defender/event-id-3002-protection-failure`](windows/defender/event-id-3002-protection-failure/): Defender 3002/2001/2003: protection or update failure, tampering check
- [`windows/defender/event-id-5001-5007-5013-tampering`](windows/defender/event-id-5001-5007-5013-tampering/): Defender 5001/5007/5013: protection disabled or weakened
- [`windows/defender/event-id-5007-configuration-changed`](windows/defender/event-id-5007-configuration-changed/): Defender 5007: exclusion added or protection setting changed
- [`windows/exchange/mailbox-permission-abuse`](windows/exchange/mailbox-permission-abuse/): Exchange: mailbox permissions, impersonation and forwarding abuse
- [`windows/firewall/event-id-2003-2006-firewall-changes`](windows/firewall/event-id-2003-2006-firewall-changes/): Windows Firewall 2003-2006: firewall turned off or opened
- [`windows/iis/access-log-attacks`](windows/iis/access-log-attacks/): IIS W3C: web attacks, Exchange exploits and web shells in IIS logs
- [`windows/msi-installer/event-id-11707-software-installed`](windows/msi-installer/event-id-11707-software-installed/): MsiInstaller 11707: remote access or tunnelling software installed outside IT
- [`windows/ntlm/event-id-8001-outbound-ntlm`](windows/ntlm/event-id-8001-outbound-ntlm/): NTLM 8001: outbound NTLM, coercion, relay and hash leakage
- [`windows/openssh/event-id-4-sshd`](windows/openssh/event-id-4-sshd/): OpenSSH 4: inbound SSH logons, guessed passwords and sshd on a workstation
- [`windows/powershell/event-id-400-engine-state`](windows/powershell/event-id-400-engine-state/): PowerShell 400: downgrade to the PowerShell 2.0 engine
- [`windows/powershell/event-id-4104-script-block`](windows/powershell/event-id-4104-script-block/): PowerShell 4104: AD and network discovery (PowerView, ADRecon, sweeps); PowerShell 4104: AMSI bypass and logging evasion; PowerShell 4104: Defender weakened, logs cleared, history wiped; PowerShell 4104: credential access (vaults, Kerberoasting, GPP, fake prompts); PowerShell 4104: download cradle (download and run in memory); PowerShell 4104: obfuscated script blocks and decoded base64 payloads; PowerShell 4104: offensive framework (Mimikatz, PowerSploit, PowerView, Empire); PowerShell 4104: persistence (scheduled task, Run key, service, WMI); PowerShell 4104: reflective code loading (shellcode runners, Assembly.Load); PowerShell 4104: remoting for lateral movement (Invoke-Command, PSSession); PowerShell 4104: web exfiltration (uploads to file sharing and cloud storage)
- [`windows/print-service/event-id-808-316-driver-install`](windows/print-service/event-id-808-316-driver-install/): PrintService 808, 316, 31017: PrintNightmare-style printer driver loading
- [`windows/rdp-client/event-id-1024-outbound-connection`](windows/rdp-client/event-id-1024-outbound-connection/): RDPClient 1024: outbound Remote Desktop to other machines
- [`windows/security-log/event-id-1102-log-cleared`](windows/security-log/event-id-1102-log-cleared/): Security 1102 / System 104: event logs cleared, and what happened just before
- [`windows/security-log/event-id-4616-system-time-changed`](windows/security-log/event-id-4616-system-time-changed/): Security 4616: system time changed by a non-system process
- [`windows/security-log/event-id-4624-logon`](windows/security-log/event-id-4624-logon/): Security 4624: pass-the-hash and overpass-the-hash logons; Security 4624: service or computer account used interactively; Security 4624: suspicious Remote Desktop logon
- [`windows/security-log/event-id-4625-failed-logon`](windows/security-log/event-id-4625-failed-logon/): Security 4625: brute force against one account (RDP, SMB); Security 4625: password spraying and brute force
- [`windows/security-log/event-id-4648-explicit-credentials`](windows/security-log/event-id-4648-explicit-credentials/): Security 4648: explicit credential misuse and lateral movement
- [`windows/security-log/event-id-4662-directory-access`](windows/security-log/event-id-4662-directory-access/): Security 4662: DCSync (directory replication by a non-DC account)
- [`windows/security-log/event-id-4663-object-access`](windows/security-log/event-id-4663-object-access/): Security 4663: credential store read (NTDS.dit, SAM, browser logins)
- [`windows/security-log/event-id-4672-special-privileges`](windows/security-log/event-id-4672-special-privileges/): Security 4672: special privileges held or stolen
- [`windows/security-log/event-id-4673-privileged-service-called`](windows/security-log/event-id-4673-privileged-service-called/): Security 4673/4674: sensitive privileges used by an unexpected program
- [`windows/security-log/event-id-4688-process-creation`](windows/security-log/event-id-4688-process-creation/): Security 4688: suspicious process command lines
- [`windows/security-log/event-id-4692-4693-dpapi`](windows/security-log/event-id-4692-4693-dpapi/): Security 4692/4693/4662: DPAPI domain backup key theft and master key abuse
- [`windows/security-log/event-id-4697-7045-service-install`](windows/security-log/event-id-4697-7045-service-install/): System 7045 / Security 4697: malicious service installed
- [`windows/security-log/event-id-4697-service-installed`](windows/security-log/event-id-4697-service-installed/): Security 4697: service or driver installed by an attacker
- [`windows/security-log/event-id-4698-4702-scheduled-task`](windows/security-log/event-id-4698-4702-scheduled-task/): Security 4698/4702: scheduled task created or updated with a suspicious action
- [`windows/security-log/event-id-4706-4707-domain-trust`](windows/security-log/event-id-4706-4707-domain-trust/): Security 4706/4707/4716: domain or forest trust created, removed or weakened
- [`windows/security-log/event-id-4719-audit-policy-change`](windows/security-log/event-id-4719-audit-policy-change/): Security 4719: audit policy weakened
- [`windows/security-log/event-id-4720-account-created`](windows/security-log/event-id-4720-account-created/): Security 4720: backdoor account created
- [`windows/security-log/event-id-4724-4738-account-changes`](windows/security-log/event-id-4724-4738-account-changes/): Security 4724 / 4738 / 4722: account takeover by password reset or change
- [`windows/security-log/event-id-4725-4726-account-removed`](windows/security-log/event-id-4725-4726-account-removed/): Security 4725 / 4726 / 4781: accounts disabled, deleted or renamed in bulk
- [`windows/security-log/event-id-4728-4732-4756-group-membership`](windows/security-log/event-id-4728-4732-4756-group-membership/): Security 4728/4732/4756: account added to a privileged group
- [`windows/security-log/event-id-4728-4756-domain-group-changes`](windows/security-log/event-id-4728-4756-domain-group-changes/): Security 4728/4756: member added to a Tier 0 domain group
- [`windows/security-log/event-id-4738-user-account-changed`](windows/security-log/event-id-4738-user-account-changed/): Security 4738: account weakened for roasting (preauth off, no password, SPN)
- [`windows/security-log/event-id-4740-account-locked-out`](windows/security-log/event-id-4740-account-locked-out/): Security 4740: account lockouts from spraying or brute force
- [`windows/security-log/event-id-4741-4742-computer-accounts`](windows/security-log/event-id-4741-4742-computer-accounts/): Security 4741: machine account abuse (MachineAccountQuota, noPac)
- [`windows/security-log/event-id-4765-4794-domain-persistence`](windows/security-log/event-id-4765-4794-domain-persistence/): Security 4765/4794: SID History injection and DSRM backdoor
- [`windows/security-log/event-id-4768-4769-kerberos`](windows/security-log/event-id-4768-4769-kerberos/): Security 4768: AS-REP roasting (TGTs without pre-authentication); Security 4769: Kerberoasting (RC4 service tickets for many SPNs)
- [`windows/security-log/event-id-4768-tgt-requested`](windows/security-log/event-id-4768-tgt-requested/): Security 4768: overpass-the-hash (RC4 or DES TGTs for AES accounts)
- [`windows/security-log/event-id-4771-kerberos-pre-authentication-failed`](windows/security-log/event-id-4771-kerberos-pre-authentication-failed/): Security 4771: Kerberos password spraying (pre-authentication failures)
- [`windows/security-log/event-id-4776-ntlm-credential-validation`](windows/security-log/event-id-4776-ntlm-credential-validation/): Security 4776: NTLM brute force and password spraying
- [`windows/security-log/event-id-4778-4779-session-reconnect`](windows/security-log/event-id-4778-4779-session-reconnect/): Security 4778: RDP session hijacking with tscon
- [`windows/security-log/event-id-4798-4799-group-enumeration`](windows/security-log/event-id-4798-4799-group-enumeration/): Security 4799 / 4798: local group enumeration and BloodHound
- [`windows/security-log/event-id-4886-4887-certificate-services`](windows/security-log/event-id-4886-4887-certificate-services/): Security 4887: AD CS certificate abuse (ESC1, ESC4, ESC6, PKINIT)
- [`windows/security-log/event-id-5136-directory-object-modified`](windows/security-log/event-id-5136-directory-object-modified/): Security 5136: GPO abuse, shadow credentials, RBCD and AdminSDHolder
- [`windows/security-log/event-id-5140-5145-share-access`](windows/security-log/event-id-5140-5145-share-access/): Security 5140/5145: admin share lateral movement (ADMIN$, C$, PsExec, Impacket)
- [`windows/security/event-id-4624-restricted-admin-pth`](windows/security/event-id-4624-restricted-admin-pth/): Security 4624: pass-the-hash over RDP with Restricted Admin mode
- [`windows/security/event-id-4656-lsass-handle-request`](windows/security/event-id-4656-lsass-handle-request/): Security 4656/4663: LSASS memory access without Sysmon
- [`windows/security/event-id-4662-gmsa-password-read`](windows/security/event-id-4662-gmsa-password-read/): Security 4662: gMSA password and KDS root key theft
- [`windows/security/event-id-4662-laps-password-read`](windows/security/event-id-4662-laps-password-read/): Security 4662: LAPS passwords read in bulk
- [`windows/security/event-id-4688-dnsadmins-plugin-dll`](windows/security/event-id-4688-dnsadmins-plugin-dll/): Security 4688: DnsAdmins DNS server plug-in DLL (dnscmd serverlevelplugindll)
- [`windows/security/event-id-4768-user-enumeration`](windows/security/event-id-4768-user-enumeration/): Security 4768: Kerberos user enumeration and password spraying
- [`windows/security/event-id-4769-delegation-abuse`](windows/security/event-id-4769-delegation-abuse/): Security 4769: Kerberos delegation abuse (S4U tickets, RBCD)
- [`windows/security/event-id-4769-forged-tickets`](windows/security/event-id-4769-forged-tickets/): Security 4769: forged Kerberos tickets (golden and silver tickets)
- [`windows/security/event-id-4794-dsrm-password-set`](windows/security/event-id-4794-dsrm-password-set/): Security 4794: DSRM administrator password set (DSRM backdoor)
- [`windows/security/event-id-4964-special-groups-logon`](windows/security/event-id-4964-special-groups-logon/): Security 4964: Special Groups account logon (admins, break-glass, services)
- [`windows/security/event-id-5136-adminsdholder-acl-abuse`](windows/security/event-id-5136-adminsdholder-acl-abuse/): Security 5136: AdminSDHolder and domain ACL abuse (DCSync rights granted)
- [`windows/security/event-id-5136-shadow-credentials`](windows/security/event-id-5136-shadow-credentials/): Security 5136: Shadow Credentials (msDS-KeyCredentialLink written, then PKINIT)
- [`windows/security/event-id-5141-ad-object-mass-deletion`](windows/security/event-id-5141-ad-object-mass-deletion/): Security 5141: mass deletion of Active Directory objects
- [`windows/security/event-id-5145-auth-coercion`](windows/security/event-id-5145-auth-coercion/): Security 5145: authentication coercion (PetitPotam, PrinterBug, DFSCoerce)
- [`windows/sysmon/event-id-1-audio-video-capture`](windows/sysmon/event-id-1-audio-video-capture/): Sysmon 1: microphone and webcam capture with ffmpeg, recorders or capture APIs
- [`windows/sysmon/event-id-1-backup-credential-theft`](windows/sysmon/event-id-1-backup-credential-theft/): Sysmon 1: backup software credentials stolen (Veeam, Backup Exec, Commvault)
- [`windows/sysmon/event-id-1-browser-extension-install`](windows/sysmon/event-id-1-browser-extension-install/): Sysmon 1: malicious browser extension side-loaded or force-installed
- [`windows/sysmon/event-id-1-certificate-key-export`](windows/sysmon/event-id-1-certificate-key-export/): Sysmon 1: certificates and private keys exported for theft
- [`windows/sysmon/event-id-1-credential-manager-vault`](windows/sysmon/event-id-1-credential-manager-vault/): Sysmon 1: Windows Credential Manager and vault theft
- [`windows/sysmon/event-id-1-dcom-lateral-movement`](windows/sysmon/event-id-1-dcom-lateral-movement/): Sysmon 1: lateral movement over DCOM (MMC20, ShellWindows, Excel, Outlook)
- [`windows/sysmon/event-id-1-email-collection`](windows/sysmon/event-id-1-email-collection/): Sysmon 1: email collection (MailSniper, mailbox export, Outlook COM, PST theft)
- [`windows/sysmon/event-id-1-hyperv-shutdown-before-encryption`](windows/sysmon/event-id-1-hyperv-shutdown-before-encryption/): Sysmon 1: Hyper-V VMs stopped before ransomware encryption
- [`windows/sysmon/event-id-1-keylogger`](windows/sysmon/event-id-1-keylogger/): Sysmon 1: keystroke logging with PowerShell keyboard APIs or keylogger programs
- [`windows/sysmon/event-id-1-local-privesc-enumeration`](windows/sysmon/event-id-1-local-privesc-enumeration/): Sysmon 1: local privilege escalation enumeration (winPEAS, PowerUp, SharpUp)
- [`windows/sysmon/event-id-1-packet-capture`](windows/sysmon/event-id-1-packet-capture/): Sysmon 1: packet capture with netsh trace, pktmon, tshark, dumpcap or RawCap
- [`windows/sysmon/event-id-1-potato-privesc`](windows/sysmon/event-id-1-potato-privesc/): Sysmon 1: Potato privilege escalation from a service account to SYSTEM
- [`windows/sysmon/event-id-1-process-creation`](windows/sysmon/event-id-1-process-creation/): Sysmon 1: Active Directory and host discovery; Sysmon 1: BitLocker turned against its owner (ransomware encrypting volumes); Sysmon 1: Defender, firewall and event log tampering; Sysmon 1: Kerberos attack tools (Rubeus, Kekeo, Impacket, pass-the-ticket); Sysmon 1: Mimikatz and credential tool execution; Sysmon 1: NTDS.dit theft (Active Directory database copied); Sysmon 1: Office application spawning a shell, script or payload; Sysmon 1: SAM / SECURITY / SYSTEM registry hive dump (credential theft); Sysmon 1: SQL Server command execution (xp_cmdshell, CLR, Agent jobs); Sysmon 1: UAC bypass through an auto-elevating binary; Sysmon 1: Wi-Fi passwords dumped with netsh wlan key=clear; Sysmon 1: accessibility backdoor used (Sticky Keys, Utilman shell); Sysmon 1: admin share mapping, tool copy and remote execution (C$, ADMIN$); Sysmon 1: beacon sacrificial process (spawnto); Sysmon 1: browser credential and cookie theft; Sysmon 1: compile after delivery (csc, MSBuild inline tasks, Add-Type); Sysmon 1: credentials in files and GPP passwords; Sysmon 1: cryptocurrency miner (XMRig and look-alikes); Sysmon 1: data staging and exfiltration (7-Zip/RAR, rclone, MEGA, curl uploads); Sysmon 1: encoded or obfuscated PowerShell; Sysmon 1: execution from a suspicious location or a double extension; Sysmon 1: exploited Java application (Log4Shell-style); Sysmon 1: impossible process lineage (injection, PPID spoofing, masquerading); Sysmon 1: indirect command execution through forfiles, pcalua, conhost and more; Sysmon 1: masquerading binary (wrong folder or renamed); Sysmon 1: mavinject injection, CHM help files, XBAP and AppVLP proxy execution; Sysmon 1: payload decoding with certutil, PowerShell base64 or expand; Sysmon 1: port proxy and tunnel pivoting (netsh, plink, chisel, ligolo); Sysmon 1: print spooler exploitation (PrintNightmare) and rogue print processors; Sysmon 1: ransomware detonation (icacls, net stop, taskkill, wevtutil, cipher); Sysmon 1: remote execution from this host (wmic /node, WMI/CIM, sc, schtasks /s); Sysmon 1: remote execution received (PsExec, WMI, WinRM); Sysmon 1: safe-mode boot abuse (ransomware evading EDR); Sysmon 1: scheduled task created from a command line; Sysmon 1: screen capture with Steps Recorder, NirCmd or PowerShell; Sysmon 1: script host (wscript/cscript) running a delivered script; Sysmon 1: shadow copy deletion and recovery disabled (ransomware precursor); Sysmon 1: signed binary proxy execution (rundll32, regsvr32, mshta, MSBuild); Sysmon 1: unauthorised remote access tool (AnyDesk, ScreenConnect, TeamViewer); Sysmon 1: web shell (a web server starting shells and reconnaissance); Sysmon 1: wiping tools and data destruction (SDelete, cipher, format, diskpart)
- [`windows/sysmon/event-id-1-share-hunting`](windows/sysmon/event-id-1-share-hunting/): Sysmon 1: file share hunting for secrets (Snaffler, SharpShares, ShareFinder)
- [`windows/sysmon/event-id-1-signed-script-proxy`](windows/sysmon/event-id-1-signed-script-proxy/): Sysmon 1: signed Microsoft scripts used to run code (SyncAppv, pubprn, winrm)
- [`windows/sysmon/event-id-1-wsl-abuse`](windows/sysmon/event-id-1-wsl-abuse/): Sysmon 1: Linux tools run through WSL (wsl.exe, bash.exe) to evade Windows
- [`windows/sysmon/event-id-10-process-access`](windows/sysmon/event-id-10-process-access/): Sysmon 10: LSASS access and credential dumping; Sysmon 10: browser and password manager memory access; Sysmon 10: process injection and hollowing (write access to another process)
- [`windows/sysmon/event-id-11-file-create`](windows/sysmon/event-id-11-file-create/): Sysmon 11: Office template, start-up folder and add-in persistence; Sysmon 11: credential dump files (ntds.dit, hives, LSASS dumps, kirbi tickets); Sysmon 11: executable or script dropped by Office, an archive or a download tool; Sysmon 11: mass file encryption (documents rewritten under a new extension); Sysmon 11: persistence through a PowerShell profile; Sysmon 11: persistence through a Startup folder; Sysmon 11: phishing payload containers (ISO, LNK, HTA, JS, OneNote, CHM); Sysmon 11: ransom notes and files encrypted (ransomware at work); Sysmon 11: script payload dropped in a user folder; Sysmon 11: web shell page written (IIS, Exchange, Tomcat, PHP)
- [`windows/sysmon/event-id-12-13-14-registry`](windows/sysmon/event-id-12-13-14-registry/): Sysmon 12/13/14: COM hijacking (user-hive CLSID servers); Sysmon 12/13/14: IFEO debugger, SilentProcessExit and accessibility backdoors; Sysmon 12/13/14: Registry Run key and Winlogon persistence; Sysmon 12/13/14: service registry tampering (ImagePath, ServiceDll); Sysmon 13: AppInit_DLLs, AppCertDlls, netsh helper and print monitor persistence; Sysmon 13: BootExecute, time provider and LSA package autostarts; Sysmon 13: LSA tampering for credential theft (WDigest, PPL, LSA packages); Sysmon 13: Office macro and trust settings weakened; Sysmon 13: Proxy settings hijack (ProxyServer, PAC, WinHTTP); Sysmon 13: Remote Desktop enabled or weakened through the registry; Sysmon 13: Screensaver persistence (SCRNSAVE.EXE); Sysmon 13: Task Manager, regedit, cmd or drives disabled by policy; Sysmon 13: WDigest clear-text credential caching and LSA protection turned off; Sysmon 13: Winlogon helper persistence (Userinit, Shell, AppSetup, Notify)
- [`windows/sysmon/event-id-13-hidden-accounts`](windows/sysmon/event-id-13-hidden-accounts/): Sysmon 13: hidden local accounts (UserList, $ names, RID hijacking)
- [`windows/sysmon/event-id-13-rogue-root-certificate`](windows/sysmon/event-id-13-rogue-root-certificate/): Sysmon 13: Rogue root certificate installed (ROOT, AuthRoot stores)
- [`windows/sysmon/event-id-15-file-stream`](windows/sysmon/event-id-15-file-stream/): Sysmon 15: executable or script downloaded from the internet; Sysmon 15: payload hidden in an alternate data stream
- [`windows/sysmon/event-id-17-18-named-pipes`](windows/sysmon/event-id-17-18-named-pipes/): Sysmon 17/18: C2 named pipes (Cobalt Strike, Metasploit, Covenant, Empire); Sysmon 17/18: PsExec-style remote execution pipes (PSEXESVC, RemCom, PAExec)
- [`windows/sysmon/event-id-19-20-21-wmi`](windows/sysmon/event-id-19-20-21-wmi/): Sysmon 19/20/21: WMI event subscription persistence
- [`windows/sysmon/event-id-2-file-creation-time-changed`](windows/sysmon/event-id-2-file-creation-time-changed/): Sysmon 2: timestomping a dropped file
- [`windows/sysmon/event-id-22-dns-query`](windows/sysmon/event-id-22-dns-query/): Sysmon 22: DNS queries to known-bad domains; Sysmon 22: DNS tunnelling and DGA; Sysmon 22: exfil, paste and tunnel service lookups (MEGA, Pastebin, ngrok); Sysmon 22: public IP and geolocation lookups (ipify, ifconfig.me, ip-api)
- [`windows/sysmon/event-id-23-26-file-delete`](windows/sysmon/event-id-23-26-file-delete/): Sysmon 23/26: anti-forensics cleanup (logs cleared, tools and traces deleted); Sysmon 23/26: mass file deletion (wiper or ransomware)
- [`windows/sysmon/event-id-24-clipboard`](windows/sysmon/event-id-24-clipboard/): Sysmon 24: clipboard capture by a clipper
- [`windows/sysmon/event-id-25-process-tampering`](windows/sysmon/event-id-25-process-tampering/): Sysmon 25: process tampering (hollowing, doppelganging, herpaderping, ghosting)
- [`windows/sysmon/event-id-27-28-29-file-block`](windows/sysmon/event-id-27-28-29-file-block/): Sysmon 27/28/29: blocked executables and file shredding
- [`windows/sysmon/event-id-3-network-connection`](windows/sysmon/event-id-3-network-connection/): Sysmon 3: LDAP reconnaissance burst from a workstation; Sysmon 3: LOLBins and script hosts on the network (certutil, mshta, PowerShell); Sysmon 3: Office network callout (remote template, payload download); Sysmon 3: SMB and NetBIOS to the internet (NTLM hash leak, exfiltration); Sysmon 3: Tor, I2P and anonymising proxy / VPN clients; Sysmon 3: command and control beaconing; Sysmon 3: internal port scan and host discovery; Sysmon 3: lateral movement connections (SMB, WinRM, RPC, RDP); Sysmon 3: reverse shells and frameworks on unusual ports; Sysmon 3: tunnels and proxies (Tor, ngrok, cloudflared, SSH, chisel, frp)
- [`windows/sysmon/event-id-4-16-sysmon-state-and-config`](windows/sysmon/event-id-4-16-sysmon-state-and-config/): Sysmon 4/16: Sysmon tampering (service stopped, driver unloaded, config cleared)
- [`windows/sysmon/event-id-5-process-terminated`](windows/sysmon/event-id-5-process-terminated/): Sysmon 5: security tools terminated (AV, EDR, Sysmon, Wazuh, Velociraptor)
- [`windows/sysmon/event-id-6-driver-loaded`](windows/sysmon/event-id-6-driver-loaded/): Sysmon 6: vulnerable driver (BYOVD) and rootkit loads
- [`windows/sysmon/event-id-7-image-load`](windows/sysmon/event-id-7-image-load/): Sysmon 7: .NET runtime loaded into a non-.NET program (execute-assembly, Donut); Sysmon 7: DLL side-loading; Sysmon 7: Office loading the VBA engine and macro COM libraries; Sysmon 7: credential theft libraries loaded by unusual processes; Sysmon 7: untrusted DLL in a system process (LSA packages, DLL hijacking)
- [`windows/sysmon/event-id-8-create-remote-thread`](windows/sysmon/event-id-8-create-remote-thread/): Sysmon 8: process injection by CreateRemoteThread
- [`windows/sysmon/event-id-9-raw-access-read`](windows/sysmon/event-id-9-raw-access-read/): Sysmon 9: raw disk reads to steal NTDS.dit, SAM or SYSTEM
- [`windows/system-log/event-id-104-log-cleared`](windows/system-log/event-id-104-log-cleared/): System 104 / 7040: logs cleared or the Event Log service switched off
- [`windows/system-log/event-id-7036-7040-service-state`](windows/system-log/event-id-7036-7040-service-state/): System 7036 / 7040: security, logging or backup service stopped or disabled
- [`windows/system-log/event-id-7040-start-type-changed`](windows/system-log/event-id-7040-start-type-changed/): System 7040: security, logging or backup service set to Disabled
- [`windows/system/event-id-5829-zerologon`](windows/system/event-id-5829-zerologon/): System 5829: Zerologon (CVE-2020-1472) and Netlogon abuse on a DC
- [`windows/system/event-id-7031-service-crash-loop`](windows/system/event-id-7031-service-crash-loop/): System 7031: service crash loop (exploitation, agent crash, recovery program)
- [`windows/task-scheduler/event-id-106-task-registered`](windows/task-scheduler/event-id-106-task-registered/): Task Scheduler 106: suspicious, hidden or SYSTEM scheduled task registered
- [`windows/taskscheduler/event-id-141-task-deleted`](windows/taskscheduler/event-id-141-task-deleted/): Task Scheduler 141: scheduled task deleted to cover tracks
- [`windows/terminal-services/event-id-1149-rdp-authentication`](windows/terminal-services/event-id-1149-rdp-authentication/): TerminalServices 1149: RDP authentication from a public or tunnelled address
- [`windows/usb/event-id-2003-1006-usb-storage`](windows/usb/event-id-2003-1006-usb-storage/): USB storage connected: mass copy or autorun execution
- [`windows/wazuh/syscheck-registry-autoruns`](windows/wazuh/syscheck-registry-autoruns/): Wazuh syscheck: registry autostart changed (Run, Winlogon, services, IFEO)
- [`windows/wazuh/syscheck-startup-tasks`](windows/wazuh/syscheck-startup-tasks/): Wazuh file integrity: Startup folder and scheduled task files changed
- [`windows/wazuh/syscheck-system-files`](windows/wazuh/syscheck-system-files/): Wazuh file integrity: Windows system files changed
- [`windows/winrm/event-id-91-remote-shell`](windows/winrm/event-id-91-remote-shell/): WinRM 91: remote shell and lateral movement (PowerShell remoting, Evil-WinRM)
- [`windows/wmi-activity/event-id-5861-permanent-consumer`](windows/wmi-activity/event-id-5861-permanent-consumer/): WMI-Activity 5861: permanent WMI event consumer persistence
<!-- windows-attack-playbooks:end -->

<!-- linux-attack-playbooks:start -->
## Linux attack playbooks

91 playbooks, one per attack as Tetragon or the Linux logs reveal it:

- [`linux/auditd/suspicious-execve`](linux/auditd/suspicious-execve/): Suspicious commands on Linux without Tetragon (auditd execve, sudo, history)
- [`linux/auth/account-changes`](linux/auth/account-changes/): Linux accounts and groups changed (useradd, usermod, passwd, sudo, FIM)
- [`linux/auth/ftp-mail-bruteforce`](linux/auth/ftp-mail-bruteforce/): FTP and mail brute force (vsftpd, proftpd, Postfix SASL, Dovecot, Courier)
- [`linux/auth/ssh-key-auth-anomalies`](linux/auth/ssh-key-auth-anomalies/): SSH key login anomalies and authorized_keys backdoors on Linux (sshd, FIM)
- [`linux/auth/ssh-port-forwarding`](linux/auth/ssh-port-forwarding/): SSH port forwarding and tunnels on Linux (sshd logs, sockets, histories)
- [`linux/auth/sudo-su-abuse`](linux/auth/sudo-su-abuse/): Unusual sudo or su elevation to root on Linux (auth.log, sudo and PAM)
- [`linux/ci/jenkins-script-console`](linux/ci/jenkins-script-console/): Linux Jenkins: script console Groovy, credential theft and job abuse
- [`linux/cups/cups-browsed-exploit`](linux/cups/cups-browsed-exploit/): Linux: cups-browsed remote code execution (CVE-2024-47176, Foomatic PPD)
- [`linux/database/auth-bruteforce`](linux/database/auth-bruteforce/): Database login brute force (MySQL, MariaDB, PostgreSQL, MongoDB, Redis)
- [`linux/dns/dns-tunneling`](linux/dns/dns-tunneling/): Linux DNS tunneling: long labels, TXT and NULL bursts, callback domains
- [`linux/dns/zone-transfer`](linux/dns/zone-transfer/): Linux DNS server abuse: zone transfers, dynamic updates, zone files changed
- [`linux/docker/docker-abuse`](linux/docker/docker-abuse/): Linux: Docker misuse (host escape, untrusted images, docker exec, open API)
- [`linux/firewall/port-scan`](linux/firewall/port-scan/): Linux: port scans and probing in the firewall logs (iptables, ufw, firewalld)
- [`linux/firewall/rules-flushed`](linux/firewall/rules-flushed/): Linux: host firewall flushed or opened (iptables, nftables, ufw, firewalld)
- [`linux/hosting/webmin-cpanel-abuse`](linux/hosting/webmin-cpanel-abuse/): Linux: Webmin or cPanel hosting panel abused (logins, commands, spawned shells)
- [`linux/kubernetes/api-audit`](linux/kubernetes/api-audit/): Linux: Kubernetes API abuse in the audit log (secrets, exec, bad pods, admin)
- [`linux/lateral-movement/tmux-screen-hijack`](linux/lateral-movement/tmux-screen-hijack/): Hijacked tmux or screen session on Linux (sudo, auditd, history)
- [`linux/ldap/slapd-abuse`](linux/ldap/slapd-abuse/): OpenLDAP slapd abuse: anonymous binds, password spray, hash dump, admin changes
- [`linux/mail/mail-relay-abuse`](linux/mail/mail-relay-abuse/): Linux mail server abused to send spam (Postfix, Exim, Sendmail)
- [`linux/persistence/binfmt-misc`](linux/persistence/binfmt-misc/): Linux binfmt_misc handler persistence (register, binfmt.d, C flag)
- [`linux/persistence/core-pattern-abuse`](linux/persistence/core-pattern-abuse/): Linux: kernel.core_pattern abused to run code as root (sysctl, /proc/sys)
- [`linux/persistence/system-proxy-hijack`](linux/persistence/system-proxy-hijack/): Wazuh file integrity and sudo: Linux system proxy hijacked
- [`linux/persistence/systemd-user-linger`](linux/persistence/systemd-user-linger/): Linux: per-user systemd units and lingering (systemctl --user, enable-linger)
- [`linux/proxy/squid-proxy-abuse`](linux/proxy/squid-proxy-abuse/): Linux Squid proxy: payloads from bare IPs, C2 check-ins, tunnels and uploads
- [`linux/rsync/rsyncd-abuse`](linux/rsync/rsyncd-abuse/): Rsync daemon abuse: open modules read or written, exfiltration over rsync
- [`linux/samba/share-access`](linux/samba/share-access/): Samba share abuse: mass file access, admin shares, ransomware over SMB
- [`linux/snmp/community-bruteforce`](linux/snmp/community-bruteforce/): SNMP community guessing and SNMP abuse (snmpd, write access, extend)
- [`linux/sshd/compromise-after-bruteforce`](linux/sshd/compromise-after-bruteforce/): SSH account takeover after brute force (sshd, PAM and Tetragon)
- [`linux/syslog/backup-destruction`](linux/syslog/backup-destruction/): Linux: backups destroyed (restic, borg, rm -rf, snapshots, backup jobs stopped)
- [`linux/syslog/kernel-log-anomalies`](linux/syslog/kernel-log-anomalies/): Linux kernel log anomalies: unsigned modules, crashes, promiscuous mode, denials
- [`linux/syslog/security-service-stopped`](linux/syslog/security-service-stopped/): Linux: security and logging services stopped (auditd, rsyslog, Wazuh agent)
- [`linux/syslog/time-tampering`](linux/syslog/time-tampering/): Linux: system time changed or NTP disabled to hide activity
- [`linux/tetragon/collection-data-staging`](linux/tetragon/collection-data-staging/): Tetragon: data staged for theft (archives into /tmp, database dumps, split)
- [`linux/tetragon/collection-input-screen-capture`](linux/tetragon/collection-input-screen-capture/): Tetragon: keylogger, screen and clipboard capture, browser stores
- [`linux/tetragon/collection-remote-share-mount`](linux/tetragon/collection-remote-share-mount/): Tetragon: remote file share mounted or pulled (cifs, nfs, sshfs, smbclient)
- [`linux/tetragon/command-and-control-remote-access-tools`](linux/tetragon/command-and-control-remote-access-tools/): Tetragon: remote access tools (AnyDesk, TeamViewer, RustDesk, VNC, xrdp)
- [`linux/tetragon/credential-access-cloud-metadata`](linux/tetragon/credential-access-cloud-metadata/): Tetragon: cloud credentials stolen from the instance metadata service
- [`linux/tetragon/credential-access-developer-secrets`](linux/tetragon/credential-access-developer-secrets/): Tetragon: developer and application secret theft (git, npm, Vault, dotenv)
- [`linux/tetragon/credential-access-kubernetes-tokens`](linux/tetragon/credential-access-kubernetes-tokens/): Tetragon: Kubernetes token and credential theft (service account, kubelet, API)
- [`linux/tetragon/credential-access-memory-dumping`](linux/tetragon/credential-access-memory-dumping/): Tetragon: credentials dumped from process memory (mimipenguin, LaZagne, gcore)
- [`linux/tetragon/credential-access-network-sniffing`](linux/tetragon/credential-access-network-sniffing/): Tetragon: network sniffing and man-in-the-middle (tcpdump, Responder, ettercap)
- [`linux/tetragon/credential-access-ssh-keys-secrets`](linux/tetragon/credential-access-ssh-keys-secrets/): Tetragon: SSH key and credential theft (keys copied, cloud secrets, LaZagne)
- [`linux/tetragon/defense-evasion-file-hiding-timestomp`](linux/tetragon/defense-evasion-file-hiding-timestomp/): Tetragon: hidden files and timestomping (touch -r, chattr +i, dot folders)
- [`linux/tetragon/defense-evasion-hosts-dns-tampering`](linux/tetragon/defense-evasion-hosts-dns-tampering/): Tetragon: /etc/hosts and DNS resolver tampering (hosts, resolv.conf, nsswitch)
- [`linux/tetragon/defense-evasion-impair-defenses`](linux/tetragon/defense-evasion-impair-defenses/): Tetragon: security controls switched off (firewall, SELinux, EDR, audit agents)
- [`linux/tetragon/defense-evasion-kernel-parameters`](linux/tetragon/defense-evasion-kernel-parameters/): Tetragon: kernel parameters weakened (ASLR off, address leaks, IP forwarding)
- [`linux/tetragon/defense-evasion-log-tampering`](linux/tetragon/defense-evasion-log-tampering/): Tetragon: covering tracks (shell history wiped, logs deleted, logging stopped)
- [`linux/tetragon/defense-evasion-masquerading-obfuscation`](linux/tetragon/defense-evasion-masquerading-obfuscation/): Tetragon: masquerading and obfuscation (copied shells, hidden folders, padding)
- [`linux/tetragon/defense-evasion-ptrace-injection`](linux/tetragon/defense-evasion-ptrace-injection/): Tetragon: ptrace process injection (gdb, injectors, /proc/PID/mem, LD_PRELOAD)
- [`linux/tetragon/defense-evasion-rogue-ca`](linux/tetragon/defense-evasion-rogue-ca/): Tetragon: rogue root CA certificate trusted (openssl, update-ca-certificates)
- [`linux/tetragon/discovery-active-directory`](linux/tetragon/discovery-active-directory/): Tetragon: Active Directory recon and Kerberos attacks from a Linux host
- [`linux/tetragon/discovery-burst`](linux/tetragon/discovery-burst/): Tetragon: hands-on-keyboard discovery burst on a Linux host
- [`linux/tetragon/download-and-execute`](linux/tetragon/download-and-execute/): Tetragon: download and execute (curl or wget to a shell, payloads run from /tmp)
- [`linux/tetragon/execution-ci-runner-abuse`](linux/tetragon/execution-ci-runner-abuse/): Tetragon: CI runner abuse (reverse shell, runner token theft, persistence)
- [`linux/tetragon/execution-database-command-exec`](linux/tetragon/execution-database-command-exec/): Tetragon: database server running commands (PostgreSQL, MySQL, Redis)
- [`linux/tetragon/execution-package-manager-abuse`](linux/tetragon/execution-package-manager-abuse/): Tetragon: package manager abuse (pip, npm, dpkg, rpm, untrusted repos)
- [`linux/tetragon/exfiltration-tunneling`](linux/tetragon/exfiltration-tunneling/): Tetragon: tunnels and exfiltration (cloudflared, ngrok, Tor, uploads, DNS)
- [`linux/tetragon/impact-botnet-ddos-agent`](linux/tetragon/impact-botnet-ddos-agent/): Tetragon: botnet and DDoS agent (Mirai, Gafgyt, XorDDoS, Kaiji)
- [`linux/tetragon/impact-cryptomining`](linux/tetragon/impact-cryptomining/): Tetragon: cryptominer (XMRig from /tmp, mining-pool connections, rivals killed)
- [`linux/tetragon/impact-disk-wiper`](linux/tetragon/impact-disk-wiper/): Tetragon: destructive disk wiper (dd, shred, wipefs, rm -rf, backups deleted)
- [`linux/tetragon/impact-encryption-ransomware`](linux/tetragon/impact-encryption-ransomware/): Tetragon: ransomware (files encrypted with gpg or openssl, data wiped, reboot)
- [`linux/tetragon/initial-access-app-server-exploit`](linux/tetragon/initial-access-app-server-exploit/): Tetragon: exploited app server running commands (Java, Node.js, Python, PHP)
- [`linux/tetragon/lateral-movement-ssh`](linux/tetragon/lateral-movement-ssh/): Tetragon: SSH lateral movement (stolen keys, agent hijack, sshpass, port 22)
- [`linux/tetragon/offensive-tooling`](linux/tetragon/offensive-tooling/): Tetragon: offensive tools (hydra, gobuster, chisel, Impacket) on a Linux host
- [`linux/tetragon/persistence-accounts-pam-backdoor`](linux/tetragon/persistence-accounts-pam-backdoor/): Tetragon: rogue accounts and PAM backdoors (UID 0 users, PAM changes, SSH keys)
- [`linux/tetragon/persistence-autostart-other`](linux/tetragon/persistence-autostart-other/): Tetragon: autostart persistence (udev, MOTD, XDG autostart, rc.local, hooks)
- [`linux/tetragon/persistence-cron-systemd`](linux/tetragon/persistence-cron-systemd/): Tetragon: scheduled persistence (cron, systemd timers and services, at jobs)
- [`linux/tetragon/persistence-ebpf-backdoor`](linux/tetragon/persistence-ebpf-backdoor/): Tetragon: eBPF and raw-socket backdoors (bpftool, tc and XDP, BPFDoor)
- [`linux/tetragon/persistence-shell-init`](linux/tetragon/persistence-shell-init/): Tetragon: persistence in shell start-up files (.bashrc, /etc/profile, traps)
- [`linux/tetragon/persistence-sshd-config`](linux/tetragon/persistence-sshd-config/): Tetragon: sshd configured as a backdoor (sshd_config tampering, a second sshd)
- [`linux/tetragon/persistence-web-shell`](linux/tetragon/persistence-web-shell/): Tetragon: web shell on a Linux web server (Apache, nginx, PHP, Tomcat)
- [`linux/tetragon/privilege-escalation-capabilities`](linux/tetragon/privilege-escalation-capabilities/): Tetragon: Linux capabilities abuse (setcap cap_setuid, capsh, setuid(0))
- [`linux/tetragon/privilege-escalation-container-escape`](linux/tetragon/privilege-escalation-container-escape/): Tetragon: container escape (nsenter, release_agent, docker.sock, pod tokens)
- [`linux/tetragon/privilege-escalation-kernel-exploit`](linux/tetragon/privilege-escalation-kernel-exploit/): Tetragon: local privilege escalation by exploit (PwnKit, Dirty Pipe, kernel bug)
- [`linux/tetragon/privilege-escalation-sudo-suid`](linux/tetragon/privilege-escalation-sudo-suid/): Tetragon: sudo and setuid privilege escalation (sudoers, chmod +s, linpeas)
- [`linux/tetragon/reverse-shell`](linux/tetragon/reverse-shell/): Tetragon: reverse shell or interactive shell upgrade on a Linux host
- [`linux/tetragon/rootkit-kernel-module-ld-preload`](linux/tetragon/rootkit-kernel-module-ld-preload/): Tetragon: kernel and user-space rootkit (insmod, ld.so.preload, process hiding)
- [`linux/vpn/vpn-logins`](linux/vpn/vpn-logins/): VPN logins: brute force, service accounts, shared accounts (OpenVPN, strongSwan)
- [`linux/wazuh/package-install-tools`](linux/wazuh/package-install-tools/): Linux: attack tools or remote access software installed (dpkg, yum, sudo)
- [`linux/wazuh/rootcheck-anomalies`](linux/wazuh/rootcheck-anomalies/): Wazuh rootcheck: trojaned binaries, rootkit files, hidden processes (Linux)
- [`linux/wazuh/syscheck-auth-files`](linux/wazuh/syscheck-auth-files/): Wazuh FIM: authentication and access files changed (passwd, sudoers, PAM, SSH)
- [`linux/wazuh/syscheck-logging-config`](linux/wazuh/syscheck-logging-config/): Wazuh FIM: logging config tampered with (journald, rsyslog, auditd, Wazuh agent)
- [`linux/wazuh/syscheck-nfs-exports`](linux/wazuh/syscheck-nfs-exports/): Wazuh FIM: NFS exports opened up (/etc/exports, exportfs, mounts)
- [`linux/wazuh/syscheck-persistence-files`](linux/wazuh/syscheck-persistence-files/): Wazuh file integrity: Linux persistence files changed (cron, systemd, rc)
- [`linux/wazuh/syscheck-ssh-host-keys`](linux/wazuh/syscheck-ssh-host-keys/): Wazuh FIM: SSH host keys or sshd replaced (ssh_host keys, HostKey, sshd binary)
- [`linux/wazuh/syscheck-suid-created`](linux/wazuh/syscheck-suid-created/): Wazuh file integrity: new setuid or setgid files and capabilities on Linux
- [`linux/wazuh/syscheck-system-binaries`](linux/wazuh/syscheck-system-binaries/): Wazuh file integrity: Linux system binaries replaced (trojaned tools, ld.so)
- [`linux/wazuh/syscheck-web-root`](linux/wazuh/syscheck-web-root/): Wazuh file integrity: web shell or defacement in a Linux web root
- [`linux/wazuh/syscheck-web-server-config`](linux/wazuh/syscheck-web-server-config/): Wazuh FIM: web server config tampered with (nginx, Apache, Caddy)
- [`linux/web/access-log-attacks`](linux/web/access-log-attacks/): Linux web server: SQL injection, traversal, Log4Shell and scans in access logs
- [`linux/web/tomcat-manager-deploy`](linux/web/tomcat-manager-deploy/): Linux: Apache Tomcat Manager abused to deploy code (WAR upload, JSP web shell)
<!-- linux-attack-playbooks:end -->
