# Collection input screen capture

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: keylogger, screen and clipboard capture, browser stores** (`linux-tetragon-input-and-screen-capture.json`): Use it on a Tetragon alert for a keylogger (PROMPT_COMMAND, PS2, pam_tty_audit, an auditctl execve rule, a keyboard log), an X11 screen capture with xwd or import, a clipboard read with xclip, or a scan of SQLite and browser databases on a Linux host.
<!-- linux-attack-playbooks:end -->
