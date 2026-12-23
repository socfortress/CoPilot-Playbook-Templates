# Event ID 1 packet capture

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: packet capture with netsh trace, pktmon, tshark, dumpcap or RawCap** (`windows-sysmon-1-packet-capture.json`): Use it on a Sysmon process creation alert (event 1) for a packet capture on a Windows host: netsh trace start capture=yes, pktmon start --capture or etl2pcap, tshark, dumpcap, WinDump or RawCap.
<!-- windows-attack-playbooks:end -->
