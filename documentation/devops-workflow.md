# OpenShelf – End-to-End DevOps Workflow

This document explains how **Docker**, **Terraform**, **Ansible**, and **Nagios Core** work together in OpenShelf from local development through cloud provisioning, automated deployment, monitoring, and daily start/stop operations.

---

## 1. Pipeline Overview

```mermaid
flowchart LR
    A["Phase 1: Local Docker\ndocker compose up --build"] --> B["Phase 2: Terraform\ndevops/terraform/"]
    B -->|"Outputs: instance_public_ip\nssh_command, nagios_url"| C["Phase 3: Ansible\ndevops/ansible/"]
    C -->|"Role: docker"| D["Docker Engine + Compose"]
    C -->|"Role: openshelf"| E["App Stack + systemd\n(:80, :5000)"]
    C -->|"Role: nagios"| F["Phase 4: Nagios Core\nApache2 (:8080/nagios4/)"]
    E --> F
```

Each layer has a strict separation of responsibilities:

| Phase | Tool | What It Owns | Directory / Files |
|---|---|---|---|
| **1. Containerization** | Docker & Compose | Packaging React/Nginx frontend and Express API, healthchecks, local test parity | [`docker-compose.yml`](../docker-compose.yml), [`client/Dockerfile`](../client/Dockerfile), [`server/Dockerfile`](../server/Dockerfile) |
| **2. Infrastructure (IaC)** | Terraform | AWS VPC, subnet, IGW, route table, Security Group, key pair, Ubuntu 24.04 EC2 | [`devops/terraform/`](../devops/terraform/) |
| **3. Configuration & Deploy** | Ansible | Package updates, Docker installation, code sync, Vault secrets, Compose build, systemd units | [`devops/ansible/`](../devops/ansible/) |
| **4. Monitoring & Alerting** | Nagios Core 4.4.6 | Service/HTTP/API/container/resource checks, syslog alerting, password-protected web UI | [`devops/nagios/`](../devops/nagios/) |

---

## 2. Repository Structure for DevOps

```text
Ebook/
├── client/                         # React + Vite + Nginx Dockerfile & nginx.conf
├── server/                         # Express API Dockerfile + server.js
├── docker-compose.yml              # Local & base production container stack
├── startup.md                      # Step-by-step beginner startup & EC2 restart guide
├── DEVOPS.md                       # Master DevOps reference
├── documentation/                  # Architecture & workflow documentation
│   ├── system-architecture.md
│   ├── devops-workflow.md
│   ├── terraform-workflow.md
│   ├── ansible-workflow.md
│   └── nagios-workflow.md
└── devops/
    ├── terraform/                  # AWS provisioning (ap-southeast-2)
    ├── ansible/                    # Server config, deployment & Nagios automation
    └── nagios/                     # Monitoring object configs & custom shell plugins
```

---

## 3. Prerequisites (WSL2 / Control Node)

All cloud provisioning and deployment commands are executed from **WSL2 (Ubuntu 24.04)** on Windows:
- **Terraform** `>= 1.17.0`
- **AWS CLI v2** authenticated (`aws sts get-caller-identity`)
- **Ansible Core** (`ansible`, `ansible-playbook`, `ansible-vault`)
- **SSH Key Pair**: `~/.ssh/openshelf-aws` (private key, `chmod 600`) and `~/.ssh/openshelf-aws.pub` (public key)
- **Ansible Vault Secrets**: `devops/ansible/group_vars/all/vault.yml` copied from [`vault.example.yml`](../devops/ansible/group_vars/all/vault.example.yml)

---

## 4. Full Provisioning-to-Monitoring Sequence

1. **Verify Local Containers (Optional Pre-flight)**:
   - Run `docker compose up -d --build` in the project root.
   - Verify frontend at `http://localhost:3000` and backend at `http://localhost:5000/health`.
2. **Provision Infrastructure with Terraform** ([details](./terraform-workflow.md)):
   - Set your current operator CIDR (`my_public_ip = "<YOUR_IP>/32"`) in `devops/terraform/terraform.tfvars`.
   - Run `terraform init`, `terraform validate`, `terraform plan`, and `terraform apply`.
   - Record `instance_public_ip` from `terraform output`.
3. **Configure & Deploy via Ansible** ([details](./ansible-workflow.md)):
   - Update `ansible_host=<EC2_PUBLIC_IP>` in [`devops/ansible/inventory.ini`](../devops/ansible/inventory.ini).
   - Verify SSH connectivity with `ansible all -i inventory.ini -m ping`.
   - Execute `ansible-playbook -i inventory.ini playbook.yml` (with `--ask-vault-pass` if encrypted; on WSL2 use `ANSIBLE_PIPELINING=False` after clearing `~/.ansible/cp/*`).
   - Ansible runs roles in order: `docker` → `openshelf` → `nagios`.
4. **Verify Application & Nagios Monitoring** ([details](./nagios-workflow.md)):
   - Frontend: `http://<EC2_PUBLIC_IP>/` (HTTP `200`)
   - Backend Health: `http://<EC2_PUBLIC_IP>:5000/health` (`{"status":"ok"}`)
   - Nagios Dashboard: `http://<EC2_PUBLIC_IP>:8080/nagios4/` (HTTP Basic Auth)

---

## 5. Secrets & Git Hygiene

Sensitive files are excluded via [`.gitignore`](../.gitignore) and never committed to source control:
- Application secrets (`server/.env`) — rendered on EC2 (`0600`) from Ansible Vault (`vault.yml`).
- Nagios dashboard password (`vault_nagios_admin_password`) — written to `/etc/nagios4/htpasswd.users` (`0640`) with `no_log: true`.
- Terraform state (`terraform.tfstate*`) and `terraform.tfvars` — kept local while committing [`.terraform.lock.hcl`](../devops/terraform/.terraform.lock.hcl).
- SSH private key (`~/.ssh/openshelf-aws`) — kept outside the repository in `~/.ssh/`.

---

## 6. Day-to-Day Operational Lifecycle

### Stopping EC2 (Cost Control)
- Stop (do **not** terminate) `openshelf-dev-server` in AWS EC2 Console.
- Do **not** run `terraform destroy` unless retiring the environment completely.
- Stopping preserves the encrypted EBS volume, Docker images, `/opt/openshelf`, systemd services, and `/etc/nagios4/`.

### Restarting After an EC2 Stop/Start
When EC2 restarts without an Elastic IP, AWS assigns a **new Public IPv4 address** (and your ISP may also assign you a new home/office IP):
1. Start the EC2 instance and wait for `2/2 checks passed`.
2. If your public IP changed, update `my_public_ip` in `devops/terraform/terraform.tfvars` and run `terraform apply` (updates Security Group rules for ports `22` and `8080`).
3. Update `ansible_host` in `devops/ansible/inventory.ini` to the new EC2 IP.
4. Test with `ansible all -i inventory.ini -m ping`.
5. Run `ANSIBLE_PIPELINING=False ansible-playbook -i inventory.ini playbook.yml` so `openshelf-frontend` rebuilds with the new `VITE_API_URL=http://<NEW_EC2_IP>:5000` (Docker containers and Nagios start automatically on boot, while the Ansible run updates the frontend API endpoint).

### Full Teardown
Only when permanently deleting all AWS resources:
```bash
cd devops/terraform && terraform destroy
```

---

## Detailed Workflows

- [System Architecture](./system-architecture.md)
- [Terraform Workflow](./terraform-workflow.md)
- [Ansible Workflow](./ansible-workflow.md)
- [Nagios Workflow](./nagios-workflow.md)
