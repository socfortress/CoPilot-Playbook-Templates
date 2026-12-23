# Credential access kubernetes tokens

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: Kubernetes token and credential theft (service account, kubelet, API)** (`linux-tetragon-k8s-token-theft.json`): Use it on a Tetragon alert for Kubernetes credentials stolen on a Linux node or pod: a service account token read by hand or through kubectl exec, the kubelet's certificate, admin.conf or the control plane's keys read or copied off, the API server or the kubelet called with a stolen token, secrets d
<!-- linux-attack-playbooks:end -->
