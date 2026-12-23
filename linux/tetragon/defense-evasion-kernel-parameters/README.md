# Defense evasion kernel parameters

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: kernel parameters weakened (ASLR off, address leaks, IP forwarding)** (`linux-tetragon-kernel-parameter-tampering.json`): Use it on an alert for a kernel parameter changed with sysctl or a write into /proc/sys on a Linux host: ASLR turned off, kptr_restrict or dmesg_restrict lowered, unprivileged BPF or user namespaces reopened, module signature checks disabled, or IP forwarding and proxy ARP turned on to route or inte
<!-- linux-attack-playbooks:end -->
