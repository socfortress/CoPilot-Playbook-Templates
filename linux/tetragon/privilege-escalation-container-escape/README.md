# Privilege escalation container escape

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: container escape (nsenter, release_agent, docker.sock, pod tokens)** (`linux-tetragon-container-escape.json`): Use it on a Tetragon alert for a container escape or the container runtime abused on a Linux host: nsenter into the host's namespaces, a chroot into the host's filesystem, a cgroup release_agent or core_pattern written, docker.sock or containerd.sock used from a container, a privileged container sta
<!-- linux-attack-playbooks:end -->
