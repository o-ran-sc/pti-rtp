ocloud_workload
===============

Deploy sample workload(s) via the O2 DMS interface. The comma-delimited
`ocloud_workloads` variable selects which workload roles are imported.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A running O-Cloud with the O2 DMS interface reachable via ocloud_dms_host

Role Variables
--------------

- ocloud_workloads (no default; required): comma-delimited list of workloads to deploy (supported values: "oaicucp", "oaicuup", "oaidu", "ocudu_gnb", "flexric")
- ocloud_dms_host: hostname of the O2 API server providing the DMS interface (required; see ocloud_dms role)
- ocloud_dms_deployment_mgr_id: deployment manager ID where the sample workload(s) will be deployed (required; see ocloud_dms role)
- ocloud_kubeconfig: path to the kubeconfig of the cluster hosting the O2 API server (required; see ocloud_token role)

Dependencies
------------

- ocloud_dms (resolves the deployment manager kubeconfig; pulls in ocloud_token)

Example Playbook
----------------

See okd/playbooks/ocloud_workload.yml:

---
- name: Deploy sample workload(s) via O2 DMS interface
  hosts: deployer
  gather_facts: true
  roles:
    - ocloud_workload
