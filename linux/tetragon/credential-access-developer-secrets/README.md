# Credential access developer secrets

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: developer and application secret theft (git, npm, Vault, dotenv)** (`linux-tetragon-dev-secret-theft.json`): Use it on a Tetragon alert for developer or application secrets read, hunted or sent on a Linux host: `.git-credentials`, `.netrc`, `.npmrc`, `.pypirc`, Docker, gh, Terraform and Vault tokens, `.env`, wp-config.php, database.yml, appsettings.json, terraform.tfstate, or a process environment read thr
<!-- linux-attack-playbooks:end -->
