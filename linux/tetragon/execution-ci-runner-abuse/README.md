# Execution ci runner abuse

<!-- linux-attack-playbooks:start -->
## Attack playbooks

One playbook per attack, as Tetragon or the Linux logs reveal it. Each one reads the host's Wazuh events and Velociraptor artifacts, posts what it found, and asks before containing the host.

- **Tetragon: CI runner abuse (reverse shell, runner token theft, persistence)** (`linux-tetragon-ci-runner-abuse.json`): Use it on an alert for a self-hosted CI runner (gitlab-runner, a GitHub Actions or Azure Pipelines agent, a Jenkins agent, Buildkite) on a Linux host doing what pipelines don't.
<!-- linux-attack-playbooks:end -->
