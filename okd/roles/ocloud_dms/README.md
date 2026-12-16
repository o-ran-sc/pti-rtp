ocloud_dms
==========

Retrieve a deployment manager profile via the O2 DMS interface
(`O2ims_infrastructureInventory/v2`) and template its kubeconfig for use by the
sample workload roles.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A running O-Cloud with the oran-o2ims operator exposing the O2 DMS interface

Role Variables
--------------

- ocloud_dms_host [default=~]: hostname of the O2 API server providing the DMS interface (required)
- ocloud_dms_deployment_mgr_id [default=~]: deployment manager ID where the sample workload(s) will be deployed (required)
- ocloud_dms_kubeconfig [default="~/.kube/kubeconfig.{{ ocloud_dms_deployment_mgr_id }}"]: path where the deployment manager kubeconfig is written (mode 0600)

Dependencies
------------

- ocloud_token (obtains the O2 API access token)

Example Playbook
----------------

Included as a role dependency of ocloud_workload (see
okd/roles/ocloud_workload/meta/main.yml):

---
dependencies:
  - role: ocloud_dms
