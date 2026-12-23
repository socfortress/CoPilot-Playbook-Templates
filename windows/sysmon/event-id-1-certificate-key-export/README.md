# Event ID 1 certificate key export

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Sysmon 1: certificates and private keys exported for theft** (`windows-sysmon-1-certificate-key-export.json`): Use it on a Sysmon process creation alert (event 1) for a certificate export: certutil -exportPFX, Export-PfxCertificate, mimikatz crypto::capi or crypto::certificates, SharpDPAPI certificates, or a machine key folder read or copied.
<!-- windows-attack-playbooks:end -->
