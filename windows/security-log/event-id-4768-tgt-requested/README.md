# Event ID 4768 tgt requested

<!-- windows-attack-playbooks:start -->
## Attack playbooks

One playbook per attack this event reveals. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Security 4768: overpass-the-hash (RC4 or DES TGTs for AES accounts)** (`windows-security-4768-rc4-overpass-the-hash.json`): Use it on a Kerberos TGT request alert (Security 4768) with RC4 or DES encryption, an overpass-the-hash rule, or an alert on sekurlsa::pth, Rubeus asktgt or Impacket getTGT.
<!-- windows-attack-playbooks:end -->
