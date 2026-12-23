# Persistence ebpf backdoor

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: eBPF and raw-socket backdoors (bpftool, tc and XDP, BPFDoor)** (`linux-tetragon-ebpf-abuse.json`): Use it on an alert for an eBPF program loaded with bpftool, a tc or XDP program attached to an interface, a BPFDoor-style packet-socket backdoor or an ICMP shell on a Linux host.
<!-- linux-attack-playbooks:end -->
