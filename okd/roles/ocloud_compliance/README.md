ocloud_compliance
=================

Automates execution of the O-RAN O2 IMS compliance tests from the
[it/test](https://gerrit.o-ran-sc.org/r/q/project:it/test) repository against
a deployed O-Cloud: clone the tests, provision the Robot Framework virtual
environment, discover the O-Cloud/location/deployment manager IDs via the O2
API, create the SSH user for the test suite, run a mock SMO container, execute
the O2IMS compliance test suite, and stop the mock SMO.

Requirements
------------

- See okd/README.md for Python/Ansible module dependencies
- Access to the target O-Cloud cluster with a valid KUBECONFIG
- A running O-Cloud with the oran-o2ims operator installed (see ocloud_platform_o2ims)
- Ansible Vault encrypted SSH credentials (see below)

Role Variables
--------------

- ocloud_kubeconfig (no default; required): path to the kubeconfig of the cluster hosting the O2 API server
- ocloud_compliance_repo [default="https://gerrit.o-ran-sc.org/r/it/test.git"]: it/test repo to clone
- ocloud_compliance_resource_type (no default; required): name of a resource type associated with the target O-Cloud
- ocloud_compliance_resource_desc_substring (no default; required): substring of a resource description associated with the target O-Cloud
- ocloud_compliance_deployment_manager [default=~]: deployment manager name; auto-discovered via the O2 API when unset
- ocloud_compliance_ocloud_id [default=~]: O-Cloud ID; auto-discovered via the O2 API when unset
- ocloud_compliance_location_id [default=~]: location ID; auto-discovered via the O2 API when unset
- ocloud_compliance_o2ims_port [default=443]: port of the O2 API server
- ocloud_compliance_o2ims_protocol [default="https"]: protocol of the O2 API server
- ocloud_compliance_ssh_host [default="localhost"]: host the compliance test SSH user is created on
- ocloud_compliance_ssh_port [default=22]: SSH port for the compliance test user
- ocloud_compliance_ssh_user [default="robot"]: SSH user created for compliance testing
- ocloud_compliance_ssh_password [default=random]: password for the compliance test SSH user (set via vault; see below)
- ocloud_compliance_smo_host [default="{{ ansible_default_ipv4['address'] }}"]: host where the mock SMO listens
- ocloud_compliance_smo_port [default=1080]: port where the mock SMO listens
- ocloud_compliance_smo_protocol [default="https"]: protocol of the mock SMO
- ocloud_compliance_notification_endpoint [default=~]: notification endpoint of the mock SMO
- ocloud_compliance_notification_resource_address [default=~]: notification resource address
- ocloud_compliance_notification_publisher_endpoint [default=~]: notification publisher endpoint

Dependencies
------------

- ocloud_token (obtains the O2 API access token)

Example Playbook
----------------

See okd/playbooks/ocloud_compliance.yml:

---
- name: Execute O2 compliance tests
  hosts: deployer
  gather_facts: true
  roles:
    - ocloud_compliance

Setting Up SSH Credentials (REQUIRED)
-------------------------------------

### Step 1: Navigate to Your Inventory

```bash
cd /path/to/okd/inventory
```

### Step 2: Create or Edit Vault File

Create a new encrypted vault file (opens your editor):

```bash
ansible-vault create group_vars/all/vault.yml
```

Or edit an existing encrypted vault:

```bash
ansible-vault edit group_vars/all/vault.yml
```

You will be prompted for a vault password. Use a strong password and store it
securely.

### Step 3: Add Credentials to Vault

Inside the vault editor, add your SSH credentials as plain YAML:

```yaml
---
# SSH credentials for O2 compliance testing
ocloud_compliance_ssh_user: your-actual-username
ocloud_compliance_ssh_password: your-actual-password
```

Replace `your-actual-username` and `your-actual-password` with your real
credentials.

### Step 4: Save and Exit

Save the file and exit your editor. The entire vault file will be automatically
encrypted when you save.

### Step 5: Verify Encryption

Verify the vault file is encrypted:

```bash
# This should show encrypted content:
cat group_vars/all/vault.yml

# This should show decrypted content (requires vault password):
ansible-vault view group_vars/all/vault.yml
```

**Note:** The entire vault file is encrypted using `ansible-vault encrypt`.
You can add multiple secrets to the same vault file.

Running the Playbook
--------------------

```bash
ansible-playbook -i inventory playbooks/ocloud_compliance.yml \
  --ask-vault-pass \
  -e ocloud_kubeconfig=$KUBECONFIG \
  -e ocloud_compliance_resource_type="HPE/ProLiant DL360 Gen10 Plus (P28948-B21)" \
  -e ocloud_compliance_resource_desc_substring="DL360"
```

Security Notes
--------------

- **NEVER** commit plaintext credentials to version control
- **ALWAYS** use `ansible-vault` for sensitive variables
- Use `--ask-vault-pass` or `--vault-password-file` when running playbooks
- Restrict vault file permissions: `chmod 600 group_vars/all/vault*.yml`
- Rotate credentials regularly
