# OpenShelf – Ansible Workflow

This document explains how **Ansible** configures the EC2 server, deploys the containerized OpenShelf application, sets up boot persistence, and installs/configures Nagios monitoring from [`devops/ansible/`](../devops/ansible/).

---

## 1. Configuration & Inventory Layout

```text
devops/ansible/
├── ansible.cfg                         # Inventory path, SSH key, timeout=60, become=True
├── inventory.ini                       # [openshelf] -> openshelf_server (EC2 public IP)
├── playbook.yml                        # Executes roles: docker -> openshelf -> nagios
├── group_vars/all/
│   ├── vars.yml                        # Non-secret ports, paths, vite_api_url, Nagios thresholds
│   ├── vault.example.yml               # Template for required Vault variables
│   └── vault.yml                       # Real secrets (gitignored; encrypted via ansible-vault)
└── roles/
    ├── docker/                         # Docker CE, Compose plugin, daemon & group setup
    ├── openshelf/                      # App sync, .env, compose override, build & systemd unit
    └── nagios/                         # Nagios Core 4, Apache (:8080), Basic Auth & checks
```

### Key `ansible.cfg` Settings ([`ansible.cfg`](../devops/ansible/ansible.cfg))
- `inventory = inventory.ini`
- `remote_user = ubuntu`
- `private_key_file = ~/.ssh/openshelf-aws`
- `timeout = 60`
- `[privilege_escalation]`: `become = True`, `become_method = sudo`, `become_user = root`

---

## 2. Playbook Execution Flow (`playbook.yml`)

[`playbook.yml`](../devops/ansible/playbook.yml) targets `[openshelf]`, gathers facts, loads `vars.yml` and `vault.yml` (falling back to `vault.example.yml`), and runs three tagged roles sequentially:

```mermaid
flowchart TD
    START["ansible-playbook -i inventory.ini playbook.yml"] --> DOCKER
    subgraph DOCKER["Role 1: docker (tags: docker, system)"]
        D1["Update apt cache & install prerequisites\n(curl, gnupg, rsync, tar)"] --> D2["Add Docker GPG key & apt repo"]
        D2 --> D3["Install docker-ce, containerd.io,\ndocker-compose-plugin"]
        D3 --> D4["Enable/start docker & containerd\nAdd ubuntu to docker group"]
    end
    DOCKER --> APP
    subgraph APP["Role 2: openshelf (tags: openshelf, app, deploy)"]
        A1["Create /opt/openshelf & server/uploads"] --> A2["Sync repo via rsync (excluding .git,\nnode_modules, .env, tfstate, vault.yml)"]
        A2 --> A3["Render server/.env (mode 0600, no_log)"]
        A3 --> A4["Render docker-compose.override.yml\n(VITE_API_URL = http://EC2_IP:5000)"]
        A4 --> A5["Deploy & enable /etc/systemd/system/openshelf.service"]
        A5 --> A6["Run docker compose up -d --build --remove-orphans"]
        A6 --> A7["Verify localhost:5000/health (HTTP 200)\nVerify localhost:80/ (HTTP 200)"]
    end
    APP --> NAGIOS
    subgraph NAGIOS["Role 3: nagios (tags: nagios, monitoring)"]
        N1["Install nagios4, monitoring-plugins, apache2"] --> N2["Configure Apache on :8080 & Basic Auth"]
        N2 --> N3["Deploy plugins & conf.d/*, fix nagios.cfg"]
        N3 --> N4["Validate (nagios4 -v) & enable/start nagios4 + apache2"]
    end
```

---

## 3. Variables & Secret Management

### Non-Sensitive Variables ([`vars.yml`](../devops/ansible/group_vars/all/vars.yml))
- **Paths & Users**: `app_dir: /opt/openshelf`, `app_user: ubuntu`, `app_group: ubuntu`.
- **Ports & URLs**: `client_port: 80`, `server_port: 5000`, `vite_api_url: "http://{{ ansible_host }}:{{ server_port }}"`.
- **Deployment mode**: `app_deploy_method: "local"` (uses `ansible.posix.synchronize` from the workspace; `"git"` mode also supported via `repo_url` / `repo_branch: "devops"`).
- **Nagios settings**: `nagios_port: 8080`, `nagios_admin_user: "nagiosadmin"`, CPU/memory/disk thresholds.

### Vault Variables ([`vault.example.yml`](../devops/ansible/group_vars/all/vault.example.yml))
Required keys stored in `group_vars/all/vault.yml` (never committed to Git):
- `vault_jwt_secret`
- `vault_mongodb_uri`
- `vault_cloudinary_cloud_name`, `vault_cloudinary_api_key`, `vault_cloudinary_api_secret`
- `vault_nagios_admin_password`

Encrypt `vault.yml` using:
```bash
ansible-vault encrypt group_vars/all/vault.yml
```

---

## 4. Standard Execution Workflow

Run inside WSL2 from [`devops/ansible/`](../devops/ansible/):

```bash
cd "/mnt/c/Users/ASUS/Documents/PROJECTS/2 Ongoing Projects/Ebook/devops/ansible"
export ANSIBLE_CONFIG=ansible.cfg
```

### Step 1: Update `inventory.ini` with EC2 Public IP
Update the `openshelf_server` line (avoiding comment lines):
```bash
sed -i "s/^openshelf_server ansible_host=[^ ]*/openshelf_server ansible_host=<EC2_PUBLIC_IP>/" inventory.ini
```
Or extract directly from Terraform output:
```bash
EC2_IP=$(terraform -chdir=../terraform output -raw instance_public_ip)
sed -i "s/^openshelf_server ansible_host=[^ ]*/openshelf_server ansible_host=${EC2_IP}/" inventory.ini
```

### Step 2: Test SSH & Privilege Escalation
```bash
rm -f ~/.ansible/cp/*
ansible all -i inventory.ini -m ping
```
Expected output:
```json
openshelf_server | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### Step 3: Validate Playbook Syntax
```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
```

### Step 4: Run Playbook
> **WSL2 Note**: Using `rm -f ~/.ansible/cp/*` and `ANSIBLE_PIPELINING=False` prevents stale SSH ControlMaster sockets and sudo prompt timeouts over high-latency connections.

**Full deployment (Docker + OpenShelf + Nagios):**
```bash
rm -f ~/.ansible/cp/*
ANSIBLE_PIPELINING=False ansible-playbook -i inventory.ini playbook.yml
```
*(Add `--ask-vault-pass` if `vault.yml` is encrypted.)*

**Tag-scoped runs (update only one layer):**
```bash
# Re-deploy only application containers (e.g., after EC2 IP change or code edit):
ANSIBLE_PIPELINING=False ansible-playbook -i inventory.ini playbook.yml --tags openshelf

# Re-configure only Nagios monitoring:
ANSIBLE_PIPELINING=False ansible-playbook -i inventory.ini playbook.yml --tags nagios
```

---

## 5. Handlers & Reboot Persistence

- **Docker handler**: Restarts `docker.service`.
- **OpenShelf handler**: Runs `systemctl daemon-reload` and restarts `openshelf.service` (`openshelf.service.j2` invokes `docker compose up -d --remove-orphans` after `docker.service` and `network-online.target`).
- **Nagios handlers**: Restart `nagios4.service` and `apache2.service` on configuration changes.

---

## Related Documentation

- [System Architecture](./system-architecture.md)
- [DevOps Workflow](./devops-workflow.md)
- [Terraform Workflow](./terraform-workflow.md)
- [Nagios Workflow](./nagios-workflow.md)
