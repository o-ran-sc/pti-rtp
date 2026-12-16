setup_http_store
================

Set up an HTTP store (podman container running httpd) which serves files over
HTTP, used e.g. to distribute the O-Cloud platform boot image to bare metal
hosts via Redfish virtual media (see ocloud_infra_baremetal).

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- containers.podman collection (see okd/requirements.yml)

Role Variables
--------------

- http_store_container_name [default=http_store]: podman container name
- http_store_pod_name [default=http_store_pod]: podman pod name
- http_dir [default=/opt/http_store]: base directory for the HTTP store
- http_data_dir [default="{{ http_dir }}/data"]: directory served over HTTP
- http_store_dir [default="{{ iso_download_dest_path | default('/opt/http_store/data') }}"]: directory where served files are placed
- http_port [default=80]: port published by the container
- http_host [default="http://{{ hostvars['http_store']['ansible_host'] }}:{{ http_port }}"]: URL of the HTTP store
- container_image [default="quay.io/fedora/httpd-24:latest"]: httpd container image; changing it may require changing env vars/volumes in the task
- file_owner [default="{{ ansible_env.USER }}"]: owner of the store directories
- file_group [default="{{ file_owner }}"]: group of the store directories
- test_file_name [default="http_test"]: test file used to validate the store

Dependencies
------------

None.

Example Playbook
----------------

See okd/playbooks/deploy_http_store.yml:

---
- name: Install and http_store service
  hosts: http_store
  gather_facts: false
  roles:
    - role: setup_http_store
