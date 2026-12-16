ocloud_workload_oaicucp
=======================

Deploy the OAI CU-CP (central unit control plane) sample workload from the OAI
orchestration Helm charts onto the O-Cloud via its deployment manager
kubeconfig.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- Internet access (or a mirror) for the Helm tarball and OAI charts repo
- An AMF reachable at ocloud_workload_oaicucp_amf_host (e.g. OAI CN5G)

Role Variables
--------------

- ocloud_workload_oaicucp_repo_url [default="https://gitlab.eurecom.fr/oai/orchestration/charts.git"]: OAI charts repo URL
- ocloud_workload_oaicucp_repo_version [default="main"]: branch to clone
- ocloud_workload_oaicucp_namespace [default="oai-cu-cp"]: namespace for the Helm release
- ocloud_workload_oaicucp_helm_url [default="https://get.helm.sh/helm-v3.18.2-linux-amd64.tar.gz"]: Helm tarball downloaded into the staging dir
- ocloud_workload_oaicucp_amf_host [default="oai-amf.oai-5g.svc"]: AMF host the CU-CP connects to
- ocloud_workload_oaicucp_image_url [default="docker.io/oaisoftwarealliance/oai-gnb"]: CU-CP container image
- ocloud_workload_oaicucp_image_tag [default="develop"]: CU-CP container image tag

Dependencies
------------

- ocloud_dms (provides ocloud_dms_kubeconfig used as the Helm kubeconfig)

Example Playbook
----------------

Imported by the ocloud_workload role when "oaicucp" is in ocloud_workloads
(see okd/playbooks/ocloud_workload.yml):

---
- name: Deploy workload - OAI CU-CP
  ansible.builtin.import_role:
    name: "ocloud_workload_oaicucp"
  when: '"oaicucp" in ocloud_workloads_list'
