setup_ntp
=========

Deploy and configure a chrony NTP server: install chrony if missing, template
chrony.conf with the configured pool servers and access rules, open the
firewall for the NTP service, enable/start chronyd and validate
synchronization.

See okd/playbooks/deploy_ntp.yml if an NTP server needs to be deployed for the
O-Cloud nodes (ocloud_ntp_servers).

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- ansible.posix collection for firewalld (see okd/requirements.yml)

Role Variables
--------------

- ntp_pool_servers [default="[0-3].us.pool.ntp.org"]: upstream NTP pool servers to sync from
- enable_logging [default=false]: enable chrony measurement/statistics/tracking logs
- ntp_server_allow [default="[]"]: networks/hosts allowed to query this NTP server (chrony "allow" directives)

Dependencies
------------

None.

Example Playbook
----------------

See okd/playbooks/deploy_ntp.yml:

---
- name: Setup NTP
  hosts: ntp_host
  gather_facts: false
  roles:
    - role: setup_ntp
