ocloud_token
============

Obtain an O2 API access token from the O-Cloud: create the `test-client`
service account and token secret in the `oran-o2ims` namespace, bind the
`oran-o2ims-admin-role` ClusterRole, and decode the token into the
`ocloud_token` fact for use by O2 client roles (ocloud_dms,
ocloud_compliance).

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- A running OKD cluster with the oran-o2ims operator installed
  (see ocloud_platform_o2ims role)

Role Variables
--------------

- ocloud_kubeconfig [default=~]: path to the kubeconfig of the cluster hosting the O2 API server (required)

Dependencies
------------

- ocloud_platform_o2ims (target cluster running the O2 API server)

Example Playbook
----------------

Included as a role dependency of ocloud_dms and ocloud_compliance (see
okd/roles/ocloud_dms/meta/main.yml):

---
dependencies:
  - role: ocloud_token
