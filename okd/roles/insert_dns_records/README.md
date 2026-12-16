insert_dns_records
==================

Set up `dnsmasq` (either directly or via `NetworkManager`), inserting the DNS A
records required for OpenShift/OKD install: api, api-int and *.apps entries
plus optional node, BMC and extra records, then validate the records resolve
using `dig`.

See okd/playbooks/deploy_dns.yml if a DNS server needs to be deployed for the
O-Cloud install (ocloud_dns_servers).

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- bind-utils (provides dig) on the DNS host

Role Variables
--------------

- domain [default="{{ cluster_name }}.{{ base_dns_domain }}"]: base domain for the DNS entries
- cluster_name (no default; required): cluster name used to build the domain
- base_dns_domain (no default; required): base DNS domain used to build the domain
- api_vip (no default; required): virtual IP for the cluster API
- ingress_vip (no default; required): virtual IP for the cluster ingress
- dns_service_name [default="NetworkManager"]: service managing the DNS records (supported values: "NetworkManager", "dnsmasq")
- dns_entries_file_name [default="dnsmasq.{{ cluster_name }}.conf"]: dnsmasq config file name
- dns_records [default="api/api-int/apps records generated from the VIPs"]: DNS records for the cluster entry points
- node_dns_records [default={}]: DNS records for the nodes of the OpenShift cluster
- extra_dns_records [default={}]: DNS records beyond the cluster entry points and nodes
- dns_bmc_domain [default="infra.{{ base_dns_domain }}"]: domain for the BMC DNS records
- dns_bmc_address_suffix [default="-bmc.{{ dns_bmc_domain }}"]: suffix for the BMC DNS records
- host_ip_keyword [default="ansible_host"]: inventory keyword holding the host IP
- write_dnsmasq_config [default=true]: write the dnsmasq configuration
- use_pxe [default=false]: enable PXE related records
- use_dhcp [default=false]: enable DHCP on the DNS server
- dhcp_lease_time [default="24h"]: DHCP lease time
- listen_addresses [default="['127.0.0.1', primary IP]"]: addresses dnsmasq listens on

The structure of `node_dns_records` and `extra_dns_records` is the same:

```yaml
node_dns_records:
  master-0:
    name: "master-0"
    address: "master-0.cluster.example.com"
    ip: "111.111.111.111"
    use_dhcp: false
extra_dns_records:
  place-0:
    name: "place-0"
    address: "place-0.cluster.example.com"
    ip: "111.111.111.114"
    use_dhcp: false
```

Dependencies
------------

None.

Example Playbook
----------------

See okd/playbooks/deploy_dns.yml:

---
- name: Setup DNS Records
  hosts: dns_host
  gather_facts: false
  roles:
    - role: insert_dns_records
