ocloud_workload_flexric
=======================

Deploy the Duranta FlexRIC near-RT RIC sample workload from the Duranta
project Helm charts onto the O-Cloud via its deployment manager kubeconfig,
with optional xApp database persistence and Multus E2 interface attachment.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- Internet access (or a mirror) for the Helm tarball and charts repo
- Multus configured on the target cluster when the E2 interface is enabled

Role Variables
--------------

- ocloud_workload_flexric_repo_url [default="https://github.com/duranta-project/helm-charts.git"]: charts repo URL
- ocloud_workload_flexric_repo_version [default="main"]: branch to clone
- ocloud_workload_flexric_namespace [default="flexric"]: namespace for the Helm release
- ocloud_workload_flexric_helm_url [default="https://get.helm.sh/helm-v3.18.2-linux-amd64.tar.gz"]: Helm tarball downloaded into the staging dir
- ocloud_workload_flexric_image_url [default="docker.io/oaisoftwarealliance/oai-flexric"]: FlexRIC container image
- ocloud_workload_flexric_image_tag [default="develop"]: FlexRIC container image tag
- ocloud_workload_flexric_xappdb_enabled [default=false]: enable the xApp database
- ocloud_workload_flexric_xappdb_size [default=1Gi]: xApp database PVC size
- ocloud_workload_flexric_xappdb_storageclass [default=""]: StorageClass for the xApp database PVC
- ocloud_workload_flexric_multus_e2_enabled [default=false]: attach a Multus macvlan interface for the E2 termination
- ocloud_workload_flexric_multus_e2_interface [default="eth0"]: host interface used by the macvlan
- ocloud_workload_flexric_multus_e2_ipaddr [default="192.168.85.90/24"]: E2 interface address (CIDR)
- ocloud_workload_flexric_multus_e2_gateway [default="192.168.85.1"]: default route for the E2 interface

Dependencies
------------

- ocloud_dms (provides ocloud_dms_kubeconfig used as the Helm kubeconfig)

Example Playbook
----------------

Imported by the ocloud_workload role when "flexric" is in ocloud_workloads
(see okd/playbooks/ocloud_workload.yml):

---
- name: Deploy workload - Duranta FlexRIC
  ansible.builtin.import_role:
    name: "ocloud_workload_flexric"
  when: '"flexric" in ocloud_workloads_list'
