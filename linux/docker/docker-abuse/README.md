# Docker abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Linux: Docker misuse (host escape, untrusted images, docker exec, open API)** (`linux-docker-abuse.json`): Use it on an alert for Docker misuse on a Linux host without Tetragon: a container mounting the host's root or docker.sock, nsenter into the host, an image from an untrusted registry or a miner's image, docker exec by a web server account, or the Docker API open on TCP without TLS.
<!-- linux-attack-playbooks:end -->
