ocloud_setup
============

Prepare the deployer environment for O-Cloud installation: gather facts, create a
staging directory with `bin`, `cfg` and `git` subdirectories, and download the
tooling used by the platform roles (OKD client, Go toolchain, yq).

The registered staging directory (`ocloud_staging_dir['path']`) is consumed by
the platform and infra roles for binaries, configs and git clones.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- Internet access (or a mirror) for the OKD client, Go and yq downloads
- Minimum 2GB available in the deployer user's home directory where the staging dir is created (see okd/README.md)

Role Variables
--------------

- ocloud_setup_okd_cli_version [default="stable-4.22"]: OKD client version to download
- ocloud_setup_okd_cli_url [default="https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp"]: base URL for OKD client downloads
- ocloud_setup_golang_url [default="https://go.dev/dl/go1.25.9.linux-amd64.tar.gz"]: Go toolchain tarball extracted into the staging dir (used by operator builds)
- ocloud_setup_yq_url [default="https://github.com/mikefarah/yq/releases/download/v4.45.1/yq_linux_amd64"]: yq binary installed into the staging dir
- ocloud_platform [default="okd"]: platform target; OKD tooling is only downloaded when set to "okd"

Dependencies
------------

None.

Example Playbook
----------------

Imported by the `ocloud` role (see okd/roles/ocloud/tasks/main.yml):

---
- name: Include ocloud_setup role
  ansible.builtin.import_role:
    name: "ocloud_setup"
  delegate_to: "{{ groups['deployer'][0] }}"
  run_once: true
