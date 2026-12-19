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

19 playbooks, one per attack as a Windows event ID reveals it:

- [`windows/sysmon/event-id-1-process-creation`](windows/sysmon/event-id-1-process-creation/): Sysmon 1: Active Directory and host discovery; Sysmon 1: Defender, firewall and event log tampering; Sysmon 1: Mimikatz and credential tool execution; Sysmon 1: Office application spawning a shell, script or payload; Sysmon 1: UAC bypass through an auto-elevating binary; Sysmon 1: cryptocurrency miner (XMRig and look-alikes); Sysmon 1: data staging and exfiltration (7-Zip/RAR, rclone, MEGA, curl uploads); Sysmon 1: encoded or obfuscated PowerShell; Sysmon 1: impossible process lineage (injection, PPID spoofing, masquerading); Sysmon 1: masquerading binary (wrong folder or renamed); Sysmon 1: remote execution received (PsExec, WMI, WinRM); Sysmon 1: shadow copy deletion and recovery disabled (ransomware precursor); Sysmon 1: signed binary proxy execution (rundll32, regsvr32, mshta, MSBuild); Sysmon 1: unauthorised remote access tool (AnyDesk, ScreenConnect, TeamViewer); Sysmon 1: web shell (a web server starting shells and reconnaissance)
- [`windows/sysmon/event-id-10-process-access`](windows/sysmon/event-id-10-process-access/): Sysmon 10: LSASS access and credential dumping
- [`windows/sysmon/event-id-3-network-connection`](windows/sysmon/event-id-3-network-connection/): Sysmon 3: command and control beaconing
- [`windows/sysmon/event-id-4-16-sysmon-state-and-config`](windows/sysmon/event-id-4-16-sysmon-state-and-config/): Sysmon 4/16: Sysmon tampering (service stopped, driver unloaded, config cleared)
- [`windows/sysmon/event-id-6-driver-loaded`](windows/sysmon/event-id-6-driver-loaded/): Sysmon 6: vulnerable driver (BYOVD) and rootkit loads
<!-- windows-attack-playbooks:end -->
