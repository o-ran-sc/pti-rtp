ocloud_platform_cgu
===================

Install the cluster-group-upgrades operator (TALM), which facilitates
automated and orchestrated upgrades of OKD clusters as required for the
O-Cloud lifecycle: clone the operator repo and run `make install deploy`.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A running OKD cluster (deployed by ocloud_platform_okd)
- Go toolchain available under the staging dir (installed by ocloud_setup)

Role Variables
--------------

- ocloud_kubeconfig [default=~]: path to the kubeconfig of the target cluster (required)
- ocloud_platform_cgu_repo_url [default="https://github.com/openshift-kni/cluster-group-upgrades-operator.git"]: operator repo clone URL
- ocloud_platform_cgu_repo_version [default="master"]: branch to clone
- ocloud_platform_cgu_version [default="4.22.0"]: operator version passed to make install deploy

Dependencies
------------

- ocloud_setup (staging dir and Go toolchain)
- ocloud_platform_okd (target cluster)

Example Playbook
----------------

Imported by the `ocloud` role (see okd/roles/ocloud/tasks/main.yml):

---
- name: Include platform role - ClusterGroupUpgrades
  ansible.builtin.import_role:
    name: "ocloud_platform_cgu"
  delegate_to: "{{ groups['deployer'][0] }}"
  run_once: true
  when: ocloud_platform == "okd"
