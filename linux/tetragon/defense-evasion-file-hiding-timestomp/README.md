# Defense evasion file hiding timestomp

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: hidden files and timestomping (touch -r, chattr +i, dot folders)** (`linux-tetragon-file-hiding-timestomp.json`): Use it on a Tetragon alert for timestamp manipulation with touch, chattr setting or removing the immutable flag, a hidden or dot-dot folder, or a mount over /proc on a Linux host.
<!-- linux-attack-playbooks:end -->
