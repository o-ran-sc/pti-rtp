ocloud
=========

Deploy and configure an O-RAN compliant O-Cloud.

This role is the orchestration entry point for the end-to-end deployment:
deployer environment setup, OKD platform install, infrastructure provisioning
(KVM VMs or bare metal via Redfish virtual media), and the operator stack
required for O-RAN O-Cloud compliance (Stolostron/ACM, cluster-group-upgrades
(TALM), MultiClusterObservability, oran-o2ims).

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies and deployer host prerequisites
- Inventory groups: `deployer` (executes the install), `ocloud` (cluster nodes), plus `kvm` for vm infrastructure or `http_store` for baremetal infrastructure; see okd/inventory-examples/
- Per-host variables on the `ocloud` group: `role` ("master"/"worker"); `installation_disk_path`, `mac_addresses` and `network_config` for baremetal nodes; `bmc_address`, `bmc_user`, `bmc_password` for baremetal BMC access
- A valid pull secret override (ocloud_platform_okd_pull_secret) stored encrypted with ansible-vault (see okd/inventory-examples/ocloud-vm-okd-aio/host_vars)
- Minimum 2GB available in the deployer user's home directory for boot image generation (see okd/README.md)

Role Variables
--------------

- ocloud_infra [default="vm"]: infrastructure target (supported values: "vm", "baremetal")
- ocloud_platform [default="okd"]: platform target
- ocloud_topology [default="aio"]: O-Cloud cluster topology (supported values: "aio", "multinode")
- ocloud_cluster_name [default="ocloud-{{ ocloud_infra }}-{{ ocloud_platform }}-{{ ocloud_topology }}"]: O-Cloud cluster name
- ocloud_domain_name [default="example.com"]: O-Cloud domain name
- ocloud_net_cidr [default="192.168.123.0/24"]: O-Cloud machine network CIDR
- ocloud_cluster_net_cidr [default="10.128.0.0/14"]: O-Cloud cluster network (pod) CIDR
- ocloud_cluster_net_hostprefix [default="23"]: subnet mask length assigned to each individual node from pod CIDR
- ocloud_service_net_cidr [default="172.30.0.0/16"]: O-Cloud service network CIDR
- ocloud_network_type [default="OVNKubernetes"]: CNI cluster network plugin
- ocloud_dns_servers [default="[]"]: list of DNS resolvers to configure (see okd/playbooks/deploy_dns.yml if a DNS server needs to be deployed)
- ocloud_ntp_servers [default="[]"]: list of NTP servers to configure (see okd/playbooks/deploy_ntp.yml if an NTP server needs to be deployed)
- ocloud_expose_dangerous_secrets [default=false]: disable no_log on sensitive tasks

Dependencies
------------

Imported in execution order (see okd/roles/ocloud/tasks/main.yml):

- ocloud_setup (deployer): staging dir and tooling downloads (OKD client, Go, yq)
- ocloud_platform_okd (deployer, when ocloud_platform == "okd"): OKD install; when ocloud_kubeconfig is set, skipped if the installed release matches ocloud_platform_okd_release
- ocloud_infra_vm (kvm host, when ocloud_infra == "vm" and a platform image was generated): provision and boot the cluster VMs; ocloud_action="cleanup" tears them down
- ocloud_infra_baremetal (deployer, when ocloud_infra == "baremetal" and a platform image was generated): boot the platform image via Redfish virtual media
- ocloud_platform_stolostron (deployer, when ocloud_platform == "okd"): multicluster hub
- ocloud_platform_cgu (deployer, when ocloud_platform == "okd"): cluster-group-upgrades operator (TALM)
- ocloud_platform_mco (deployer, when ocloud_platform == "okd"): multi-cluster observability
- ocloud_platform_o2ims (deployer, when ocloud_platform == "okd"): O2 IMS/DMS interface

Pending handlers are flushed after the infra roles so that the OKD install
completes (monitor_platform_deployment) before the operator installs run.

Example Playbook
----------------

See okd/playbooks/ocloud.yml:

---
- name: Deploy O-Cloud
  hosts: ocloud
  gather_facts: false
  roles:
    - ocloud

Deploy with an inventory copied from okd/inventory-examples/:

ansible-playbook -i inventory playbooks/ocloud.yml

For VM-based deployments, the same playbook tears the deployment down when
run with ocloud_action set to "cleanup" (prompts for confirmation before the
destructive actions; see okd/README.md Cleanup section):

ansible-playbook -i inventory playbooks/ocloud.yml -e ocloud_action=cleanup

Post-install O2 compliance testing and sample workload deployment are run
via separate playbooks that require ocloud_kubeconfig: see
okd/playbooks/ocloud_compliance.yml and okd/playbooks/ocloud_workload.yml.
