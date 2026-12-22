# windows/sysmon/event-id-7-image-load

Sysmon event ID 7 (image loaded): DLL side-loading, unsigned modules loaded by a trusted process.

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 7: .NET runtime loaded into a non-.NET program (execute-assembly, Donut)** (`windows-sysmon-7-clr-in-unusual-process.json`): Use it on a Sysmon image load alert (event 7) where clr.dll or clrjit.dll was loaded by a program that isn't a .NET program (notepad, rundll32, regsvr32, WerFault, dllhost and the like).
- **Sysmon 7: DLL side-loading** (`windows-sysmon-7-dll-sideloading.json`): Use it on a Sysmon image load alert (event 7) or any DLL side-loading or DLL hijacking alert.
- **Sysmon 7: Office loading the VBA engine and macro COM libraries** (`windows-sysmon-7-office-vba-macro-load.json`): Use it on a Sysmon image load alert (event 7) where Word, Excel, PowerPoint, Outlook or another Office application loaded the VBA engine (VBE7.DLL) or a scripting or WMI library: a document's macro running.
- **Sysmon 7: credential theft libraries loaded by unusual processes** (`windows-sysmon-7-credential-dll-load.json`): Use it on a Sysmon image load alert (event 7) naming vaultcli, samlib, dbghelp, dbgcore, comsvcs or wdigest.dll.
- **Sysmon 7: untrusted DLL in a system process (LSA packages, DLL hijacking)** (`windows-sysmon-7-unsigned-dll-in-system-process.json`): Use it on a Sysmon image load alert (event 7) naming an unsigned or invalidly signed DLL in lsass, svchost, explorer, spoolsv or winlogon, or on any alert about a security support provider, authentication package or DLL search-order hijack.
<!-- windows-attack-playbooks:end -->
