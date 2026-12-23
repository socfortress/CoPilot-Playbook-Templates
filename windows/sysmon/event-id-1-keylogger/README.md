# Event ID 1 keylogger

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: keystroke logging with PowerShell keyboard APIs or keylogger programs** (`windows-sysmon-1-keylogger.json`): Use it on a Sysmon process creation alert (event 1) for a keylogger: Get-Keystrokes or Invoke-Keylogger, PowerShell calling GetAsyncKeyState or a WH_KEYBOARD_LL hook and translating keys, raw keyboard input taken without a window, or a keylogger program such as Ardamax, Spyrix or REFOG.
<!-- windows-attack-playbooks:end -->
