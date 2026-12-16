ocloud_platform_mco
===================

Deploy the MultiClusterObservability operator components to provide metrics
and monitoring across managed clusters: create the observability namespace and
pull secret, deploy a seaweedfs S3-compatible object store (PVC, secret,
deployment and service) and create the MultiClusterObservability resource
sized to the number of control plane nodes.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A running OKD cluster with Stolostron installed (see ocloud_platform_stolostron)
- A StorageClass named by ocloud_platform_mco_storageclass (created by the ocloud_platform_okd handlers)

Role Variables
--------------

- ocloud_kubeconfig [default=~]: path to the kubeconfig of the target cluster (required)
- ocloud_platform_mco_namespace [default="open-cluster-management-observability"]: namespace for the observability resources
- ocloud_platform_mco_pull_secret [default="{{ ocloud_platform_okd_pull_secret }}"]: pull secret used by the observability components
- ocloud_platform_mco_seeweedfs_image [default="docker.io/chrislusf/seaweedfs:4.29"]: seaweedfs object store image
- ocloud_platform_mco_seaweedfs_storage_size [default="1Gi"]: PVC size for the seaweedfs object store
- ocloud_platform_mco_storageclass [default="local-storage"]: StorageClass used for observability storage
- ocloud_platform_mco_storage_size [default="10Gi"]: storage size requested by the MultiClusterObservability resource

Dependencies
------------

- ocloud_platform_okd (target cluster)
- ocloud_platform_stolostron (MultiClusterObservability CRD)

Example Playbook
----------------

Imported by the `ocloud` role (see okd/roles/ocloud/tasks/main.yml):

---
- name: Include platform role - MultiClusterObservability
  ansible.builtin.import_role:
    name: "ocloud_platform_mco"
  delegate_to: "{{ groups['deployer'][0] }}"
  run_once: true
  when: ocloud_platform == "okd"
