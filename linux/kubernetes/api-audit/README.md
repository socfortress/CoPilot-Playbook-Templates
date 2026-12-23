# Api audit

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: Kubernetes API abuse in the audit log (secrets, exec, bad pods, admin)** (`linux-kubernetes-audit.json`): Use it on a Kubernetes audit alert from a control-plane node: secrets listed in bulk, exec into a pod, a privileged or hostPath pod, a cluster-admin binding, anonymous requests allowed, or a service account acting outside its namespace.
<!-- linux-attack-playbooks:end -->
