ocloud_workload_oaidu
=====================

Deploy the OAI DU (distribution unit, FHI72) sample workload from the OAI
orchestration Helm charts onto the O-Cloud via its deployment manager
kubeconfig, including SR-IOV resource claims for the fronthaul and midhaul
networks.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- Internet access (or a mirror) for the Helm tarball and OAI charts repo
- SR-IOV networks/devices configured on the target cluster for the du_fh/du_mh resources
- A CU-CP reachable at ocloud_workload_oaidu_cu_host (see ocloud_workload_oaicucp)

Role Variables
--------------

- ocloud_workload_oaidu_repo_url [default="https://gitlab.eurecom.fr/oai/orchestration/charts.git"]: OAI charts repo URL
- ocloud_workload_oaidu_repo_version [default="main"]: branch to clone
- ocloud_workload_oaidu_namespace [default="oai-du"]: namespace for the Helm release
- ocloud_workload_oaidu_helm_url [default="https://get.helm.sh/helm-v3.18.2-linux-amd64.tar.gz"]: Helm tarball downloaded into the staging dir
- ocloud_workload_oaidu_cu_host [default="oai-cu.oai-cu-cp.svc"]: CU-CP host the DU connects to
- ocloud_workload_oaidu_image_url [default="docker.io/oaisoftwarealliance/oai-gnb-fhi72"]: DU container image
- ocloud_workload_oaidu_image_tag [default="2025.w49"]: DU container image tag
- ocloud_workload_oaidu_sriov_cplane: SR-IOV control plane interface config (resource, vlan, mac, ru_mac)
- ocloud_workload_oaidu_sriov_uplane: SR-IOV user plane interface config (resource, vlan, mac, ru_mac)
- ocloud_workload_oaidu_sriov_claims: SR-IOV resource claims requested by the DU

Dependencies
------------

- ocloud_dms (provides ocloud_dms_kubeconfig used as the Helm kubeconfig)

Example Playbook
----------------

Imported by the ocloud_workload role when "oaidu" is in ocloud_workloads
(see okd/playbooks/ocloud_workload.yml):

---
- name: Deploy workload - OAI DU
  ansible.builtin.import_role:
    name: "ocloud_workload_oaidu"
  when: '"oaidu" in ocloud_workloads_list'
