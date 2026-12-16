ocloud_workload_oaicuup
=======================

Deploy the OAI CU-UP (central unit user plane) sample workload from the OAI
orchestration Helm charts onto the O-Cloud via its deployment manager
kubeconfig.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- Internet access (or a mirror) for the Helm tarball and OAI charts repo

Role Variables
--------------

- ocloud_workload_oaicuup_repo_url [default="https://gitlab.eurecom.fr/oai/orchestration/charts.git"]: OAI charts repo URL
- ocloud_workload_oaicuup_repo_version [default="main"]: branch to clone
- ocloud_workload_oaicuup_namespace [default="oai-cu-up"]: namespace for the Helm release
- ocloud_workload_oaicuup_helm_url [default="https://get.helm.sh/helm-v3.18.2-linux-amd64.tar.gz"]: Helm tarball downloaded into the staging dir
- ocloud_workload_oaicuup_cucp_host [default="oai-cu.oai-cu-cp.svc"]: CU-CP host the CU-UP connects to
- ocloud_workload_oaicuup_image_url [default="docker.io/oaisoftwarealliance/oai-nr-cuup"]: CU-UP container image
- ocloud_workload_oaicuup_image_tag [default="develop"]: CU-UP container image tag

Dependencies
------------

- ocloud_workload_oaicucp (deploys the CU-CP that the CU-UP connects to)
- ocloud_dms (provides ocloud_dms_kubeconfig used as the Helm kubeconfig)

Example Playbook
----------------

Imported by the ocloud_workload role when "oaicuup" is in ocloud_workloads
(see okd/playbooks/ocloud_workload.yml):

---
- name: Deploy workload - OAI CU-UP
  ansible.builtin.import_role:
    name: "ocloud_workload_oaicuup"
  when: '"oaicuup" in ocloud_workloads_list'
