ocloud_platform_o2ims
=====================

Install the oran-o2ims operator which exposes the O-RAN O2 IMS/DMS interface
to the SMO: clone the oran-o2ims repo, run `make install deploy`, and patch the
controller deployment with the configured PostgreSQL image.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A running OKD cluster (deployed by ocloud_platform_okd)
- Go toolchain available under the staging dir (installed by ocloud_setup)

Role Variables
--------------

- ocloud_kubeconfig [default=~]: path to the kubeconfig of the target cluster (required)
- ocloud_platform_o2ims_repo_url [default="https://github.com/openshift-kni/oran-o2ims.git"]: oran-o2ims clone URL
- ocloud_platform_o2ims_repo_version [default="release-4.22"]: branch to clone
- ocloud_platform_o2ims_postgresql_image [default="quay.io/sclorg/postgresql-18-c10s:c10s"]: PostgreSQL image used by the oran-o2ims controller

Dependencies
------------

- ocloud_setup (staging dir and Go toolchain)
- ocloud_platform_okd (target cluster)

Example Playbook
----------------

Imported by the `ocloud` role (see okd/roles/ocloud/tasks/main.yml):

---
- name: Include platform role - oran-o2ims
  ansible.builtin.import_role:
    name: "ocloud_platform_o2ims"
  delegate_to: "{{ groups['deployer'][0] }}"
  run_once: true
  when: ocloud_platform == "okd"
