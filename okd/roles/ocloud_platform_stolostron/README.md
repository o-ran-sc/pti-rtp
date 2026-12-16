ocloud_platform_stolostron
==========================

Install and configure Stolostron (Advanced Cluster Management / multicluster
hub) to enable multi-cluster management for O-RAN O-Cloud compliance: disable
the default OperatorHub catalog sources, clone stolostron/deploy at the pinned
snapshot, install via `./start.sh`, expose the search-api Route, create the
AgentServiceConfig for assisted discovery, and enable the siteconfig component
in the MultiClusterHub CR.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A running OKD cluster (deployed by ocloud_platform_okd)
- A pull secret with access to the Stolostron registries

Role Variables
--------------

- ocloud_kubeconfig [default=~]: path to the kubeconfig of the target cluster (required)
- ocloud_platform_stolostron_repo_url [default="https://github.com/stolostron/deploy.git"]: stolostron/deploy clone URL
- ocloud_platform_stolostron_repo_version [default="main"]: branch to clone
- ocloud_platform_stolostron_snapshot [default="2.17.0-SNAPSHOT-2026-10-08-02-27-25"]: pinned snapshot deployed by ./start.sh
- ocloud_platform_stolostron_pull_secret [default="{{ ocloud_platform_okd_pull_secret }}"]: pull secret installed into the cluster
- ocloud_platform_stolostron_assisted_os_images: OS images exposed to the assisted service via the AgentServiceConfig

Dependencies
------------

- ocloud_setup (staging dir and OKD client)
- ocloud_platform_okd (target cluster)

Example Playbook
----------------

Imported by the `ocloud` role after the platform install completes (see
okd/roles/ocloud/tasks/main.yml):

---
- name: Include platform role - Stolostron
  ansible.builtin.import_role:
    name: "ocloud_platform_stolostron"
  delegate_to: "{{ groups['deployer'][0] }}"
  run_once: true
  when: ocloud_platform == "okd"
