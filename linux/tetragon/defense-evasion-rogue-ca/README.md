# Defense evasion rogue ca

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: rogue root CA certificate trusted (openssl, update-ca-certificates)** (`linux-tetragon-rogue-ca-certificate.json`): Use it on a Tetragon alert for OpenSSL making a root certificate, a certificate copied into the trust anchors (/usr/local/share/ca-certificates, /etc/pki/ca-trust/source/anchors, /usr/local/share/certs) or the CA trust store rebuilt on a Linux host.
<!-- linux-attack-playbooks:end -->
