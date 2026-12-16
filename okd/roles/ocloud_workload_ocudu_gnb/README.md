ocloud_workload_ocudu_gnb
=========================

Deploy the OCUDU gNB sample workload from the OCUDU Helm chart onto the
O-Cloud via its deployment manager kubeconfig: create the namespace and role
binding, then deploy the chart with the DPDK gNB image and an SR-IOV fronthaul
resource.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- Internet access (or a mirror) for the Helm tarball and OCUDU chart repo
- SR-IOV networks/devices configured on the target cluster for the du_fh resource
- An AMF reachable at ocloud_workload_ocudu_gnb_amf_host (e.g. Open5GS)

Role Variables
--------------

- ocloud_workload_ocudu_gnb_repo_url [default="https://gitlab.com/ocudu/ocudu_elements/ocudu_helm.git"]: OCUDU chart repo URL
- ocloud_workload_ocudu_gnb_repo_version [default="main"]: branch to clone
- ocloud_workload_ocudu_gnb_namespace [default="ocudu"]: namespace for the Helm release
- ocloud_workload_ocudu_gnb_helm_url [default="https://get.helm.sh/helm-v3.18.2-linux-amd64.tar.gz"]: Helm tarball downloaded into the staging dir
- ocloud_workload_ocudu_gnb_amf_host [default="open5gs-amf-ngap.open5gs.svc.cluster.local"]: AMF host the gNB connects to
- ocloud_workload_ocudu_gnb_amf_port [default="38412"]: AMF NGAP port
- ocloud_workload_ocudu_gnb_image_url [default="registry.gitlab.com/ocudu/ocudu/images/gnb-dpdk"]: gNB container image
- ocloud_workload_ocudu_gnb_image_tag [default="ubuntu-24.04-avx512-latest"]: gNB container image tag
- ocloud_workload_ocudu_gnb_sriov_resource [default="openshift.io/du_fh"]: SR-IOV resource requested by the gNB

Dependencies
------------

- ocloud_dms (provides ocloud_dms_kubeconfig used as the Helm kubeconfig)

Example Playbook
----------------

Imported by the ocloud_workload role when "ocudu_gnb" is in ocloud_workloads
(see okd/playbooks/ocloud_workload.yml):

---
- name: Deploy workload - OCUDU gNB
  ansible.builtin.import_role:
    name: "ocloud_workload_ocudu_gnb"
  when: '"ocudu_gnb" in ocloud_workloads_list'
