ocloud_platform_okd
===================

Install the OKD cluster using the agent-based installer: extract the
openshift-install binary for the target release, template the install config,
agent config and MachineConfig manifests, and generate the boot image
(agent.x86_64.iso). The resulting kubeconfig and image paths are exposed as
`ocloud_kubeconfig` and `ocloud_platform_image` facts for the infra roles.

When `ocloud_kubeconfig` is already set (existing cluster), the installed
release is compared against `ocloud_platform_okd_release` and the install is
skipped when they match.

Handlers monitor the deployment (wait-for bootstrap-complete/install-complete)
and create the StorageClass, PersistentVolumes and Provisioning resources
once the install completes.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A valid pull secret with access to quay.io/okd/scos-release
- Minimum 2GB available in the deployer user's home directory for boot image generation (see okd/README.md)

Role Variables
--------------

- ocloud_kubeconfig [default=~]: path to the kubeconfig of an existing cluster; when set, the installed release is compared against ocloud_platform_okd_release
- ocloud_platform_okd_release [default="4.22.0-okd-scos.10"]: OKD release to install
- ocloud_platform_okd_base_url [default="quay.io/okd/scos-release"]: release image registry/repository
- ocloud_platform_okd_pull_secret [default='{"auths":{"fake":{"auth":"aWQ6cGFzcwo="}}}']: container registry pull secret (override with a valid pull secret via the inventory vault)
- ocloud_platform_okd_ssh_pubkey [default=~]: SSH public key added to the cluster nodes
- ocloud_platform_okd_airgapped_enabled [default=false]: add imageContentSources for an air-gapped mirror registry
- ocloud_platform_okd_airgapped_registry [default=""]: air-gapped mirror registry host
- ocloud_platform_okd_airgapped_org [default=""]: air-gapped mirror registry organization
- ocloud_platform_okd_airgapped_repo [default=""]: air-gapped mirror repository name

Cluster facts consumed from the `ocloud` inventory group (see
okd/inventory-examples/): `role`, `installation_disk_path`, `mac_addresses`
and `network_config` per host.

Dependencies
------------

- ocloud_setup (provides the staging dir and OKD client; run beforehand by the ocloud role)

Example Playbook
----------------

Imported by the `ocloud` role (see okd/roles/ocloud/tasks/main.yml):

---
- name: Include platform role - {{ ocloud_platform }}
  ansible.builtin.import_role:
    name: "ocloud_platform_okd"
  delegate_to: "{{ groups['deployer'][0] }}"
  run_once: true
  when: ocloud_platform == "okd"
