# OpenShelf DevOps – Viva Questions & Answers

Comprehensive viva preparation guide covering **Terraform**, **Docker**, **Ansible**, and **Nagios**—including every question from [`question.txt`](../question.txt), grounded directly in the OpenShelf repository, plus common follow-up viva questions.

---

## Table of Contents

1. [Terraform Viva Questions](#1-terraform-viva-questions)
2. [Docker Viva Questions](#2-docker-viva-questions)
3. [Ansible Viva Questions](#3-ansible-viva-questions)
4. [Nagios Viva Questions](#4-nagios-viva-questions)
5. [End-to-End Integration & Security Add-On Questions](#5-end-to-end-integration--security-add-on-questions)

---

## 1. Terraform Viva Questions

### Q1. How is the EC2 instance connected to your laptop?
- Terraform provisions an **AWS VPC** (`10.0.0.0/16`), a **Public Subnet** (`10.0.1.0/24`) with `map_public_ip_on_launch = true`, an **Internet Gateway**, a **Route Table** routing `0.0.0.0/0` through the IGW, and a **Security Group (`openshelf-dev-sg`)**.
- Your laptop (via WSL2 Ubuntu) connects over the internet to the EC2 instance's public IPv4 address using **SSH (port `22`)** and your private key (`~/.ssh/openshelf-aws`), authenticated against the matching public key registered in AWS (`openshelf-dev-key`).
- Inbound SSH (`22`) and Nagios (`8080`) are restricted to your laptop's public IP (`var.my_public_ip`).

### Q2. What is mentioned in the `main.tf` file?
In [`devops/terraform/main.tf`](../devops/terraform/main.tf), we declare:
- **Terraform version constraint**: `required_version = ">= 1.17.0"`
- **Required providers block**: `aws` (`source = "hashicorp/aws"`, `version = "~> 5.0"`)
- **Provider configuration**: `provider "aws" { region = var.aws_region }` (defaults to `ap-southeast-2`, Sydney).

### Q3. What is mentioned in the `terraform.tfvars` file?
[`devops/terraform/terraform.tfvars`](../devops/terraform/terraform.tfvars) supplies concrete values for variables declared in `variables.tf`:
- **Required**: `my_public_ip = "<YOUR_PUBLIC_IP>/32"` (which has no default in `variables.tf`).
- **Optional overrides** (commented with defaults): `project_name`, `environment`, `aws_region`, `availability_zone`, `instance_type`, `root_volume_size_gb`, `vpc_cidr`, `public_subnet_cidr`, `ssh_public_key_path`.
- It is listed in `.gitignore` so personal IP addresses are not leaked to Git.

### Q4. What is in the `terraform.tfstate` file, and what is its work?
- `terraform.tfstate` is a JSON file maintained by Terraform that maps your `.tf` configuration blocks to **real AWS resource IDs and metadata** (for example, `vpc-0b06f7f1e5b9f6380`, `sg-076cceaec15d22f22`, `i-09f08587d77589ada`, public IP, AMI ID).
- **Its role**: On every `plan` or `apply`, Terraform compares desired `.tf` code against `terraform.tfstate` (and refreshes live AWS state) to calculate minimal diffs (add, change in-place, or destroy) without recreating existing infrastructure.
- It is gitignored because state files can contain sensitive metadata.

### Q5. Are you creating Security Groups using Terraform? If yes, in which file and how?
- **Yes**, in [`devops/terraform/resources.tf`](../devops/terraform/resources.tf) using the `aws_security_group` resource named `openshelf` (`name = "${local.prefix}-sg"` → `openshelf-dev-sg`), attached to `aws_vpc.main.id` and linked to `aws_instance.openshelf` via `vpc_security_group_ids = [aws_security_group.openshelf.id]`.

### Q6. What are ingress and egress? What are they used for in this project?
- **Ingress** defines allowed **incoming** traffic to the EC2 instance.
- **Egress** defines allowed **outgoing** traffic leaving the EC2 instance.
- **Used in OpenShelf (`openshelf-dev-sg`)**:
  - **Ingress**:
    - Port `22` (TCP): SSH from `var.my_public_ip` only.
    - Port `80` (TCP): HTTP (`0.0.0.0/0`) for OpenShelf's Nginx frontend.
    - Port `443` (TCP): HTTPS (`0.0.0.0/0`) reserved for TLS.
    - Port `8080` (TCP): Nagios Web Dashboard from `var.my_public_ip` only.
  - **Egress**:
    - All protocols/ports (`-1`, `0.0.0.0/0`) so EC2 can run `apt` updates, pull Docker Hub base images, connect to **MongoDB Atlas**, and upload/fetch media from **Cloudinary**.

### Q7. Without an AMI ID, can the EC2 instance be created?
- **No**—AWS requires an `ami` ID to launch an EC2 instance.
- However, you do **not** have to hardcode a static AMI ID. In [`devops/terraform/data.tf`](../devops/terraform/data.tf), we use a `data "aws_ami" "ubuntu_24_04"` block filtering Canonical (`owners = ["099720109477"]`) for the latest Ubuntu 24.04 LTS (`noble`) `x86_64` `gp3` AMI, and pass `ami = data.aws_ami.ubuntu_24_04.id` to `aws_instance.openshelf`. We also set `lifecycle { ignore_changes = [ami] }` so future Ubuntu AMI updates don't force instance replacement.

### Q8. Are you creating any key-pairs? How and why are you generating them?
- **Yes**, we register an AWS EC2 key pair (`aws_key_pair.openshelf`) so Ubuntu on EC2 trusts our SSH public key in `~/.ssh/authorized_keys` (password SSH login is disabled by default on AWS Ubuntu AMIs).
- **How generated**: Locally in WSL2 using `ssh-keygen`, generating a private key (kept safely on the laptop) and a public key (uploaded to AWS via Terraform).

### Q9. In which file are you creating the key-pair?
- In [`devops/terraform/resources.tf`](../devops/terraform/resources.tf) using `resource "aws_key_pair" "openshelf"`, which reads the local public key file using `public_key = file(var.ssh_public_key_path)` (default `~/.ssh/openshelf-aws.pub`).

### Q10. What is `ssh-keygen -t ed25519 -f ~/.ssh/my-terraform-key`? What is `ed25519`, `-t`, and `-f`?
- `ssh-keygen`: OpenSSH CLI utility to generate SSH key pairs.
- **`-t`** (*type*): Specifies the cryptographic algorithm (`ed25519`, `rsa`, `ecdsa`).
- **`ed25519`**: Edwards-curve Digital Signature Algorithm (EdDSA) over Curve25519—produces shorter keys (256-bit) with faster signing and stronger security per bit than traditional RSA-2048.
- **`-f`** (*file*): Specifies the output path and filename for the private key (the public key gets `.pub` appended automatically). In OpenShelf, we generated `~/.ssh/openshelf-aws` and `~/.ssh/openshelf-aws.pub`.

### Q11. How is Ansible connected to Terraform?
- **Terraform provisions** the EC2 infrastructure and outputs its dynamic public IP (`terraform output -raw instance_public_ip`).
- **Ansible consumes** that output IP inside [`devops/ansible/inventory.ini`](../devops/ansible/inventory.ini) (`ansible_host=<EC2_PUBLIC_IP>`) and connects over SSH using the key pair provisioned by Terraform.
- Automated sync command:
  ```bash
  sed -i "s/^openshelf_server ansible_host=[^ ]*/openshelf_server ansible_host=$(terraform -chdir=../terraform output -raw instance_public_ip)/" inventory.ini
  ```

### Q12. How is Nagios connected to Terraform?
- Terraform does **not** install Nagios directly, but it provisions the **network firewall boundary** for Nagios:
  1. Opens TCP port **`8080`** in `aws_security_group.openshelf` strictly for `var.my_public_ip`.
  2. Exports `nagios_url = "http://${aws_instance.openshelf.public_ip}:8080/nagios4/"` in [`outputs.tf`](../devops/terraform/outputs.tf).
  3. Provides the Ubuntu 24.04 EC2 host where Ansible later installs and configures Nagios Core.

### Q13. Why are you using `resources.tf`, and what is its use?
- `resources.tf` separates **infrastructure declarations** (VPC, subnet, IGW, route table, SG, key pair, EC2) from provider settings (`main.tf`), inputs (`variables.tf`), AMI lookups (`data.tf`), naming locals (`locals.tf`), and outputs (`outputs.tf`). This modular layout makes Terraform code readable and maintainable.

### Q14. You have to create 3 resources: R1, R2, and R3, where R1 depends on R2 and R2 depends on R3. How do you ensure that order?
Terraform builds a **Directed Acyclic Graph (DAG)** using two mechanisms:
1. **Implicit dependencies (Preferred)**: Reference an attribute of R3 inside R2, and R2 inside R1 (e.g., `aws_subnet.public` references `aws_vpc.main.id`, and `aws_instance.openshelf` references `aws_subnet.public.id`). Terraform automatically orders `R3 -> R2 -> R1`.
2. **Explicit dependencies (`depends_on`)**: When a dependency has no attribute reference (such as an IAM policy or route dependency), add `depends_on = [R3]` inside R2 and `depends_on = [R2]` inside R1.

### Q15. What if R2 is not created—will R1 be created?
- **No.** Because R1 depends on R2 in the Terraform dependency graph, if R2 fails during `terraform apply`, Terraform aborts that branch of the graph and **does not create R1** (while R3, which already succeeded before R2, remains recorded in `terraform.tfstate`).

### Terraform Add-On Questions
- **What security hardening did you apply to EC2 in Terraform?**
  - **IMDSv2 enforced** (`http_tokens = "required"`), **encrypted `gp3` EBS volume** (`encrypted = true`), and **least-privilege Security Group** (port `22` and `8080` restricted to `/32` operator IP).
- **What is `.terraform.lock.hcl`, and why do we commit it?**
  - It locks the exact AWS provider version and cryptographic hashes so every team member/machine downloads the same verified provider binary during `terraform init`.
- **What is the difference between stopping EC2 vs `terraform destroy`?**
  - Stopping EC2 halts compute billing while keeping the EBS disk, containers, and Nagios config intact (assigning a new public IP on restart). `terraform destroy` permanently deletes the EC2 instance, VPC, SG, and EBS volume.

---

## 2. Docker Viva Questions

### Q1. You don't have Docker Desktop on your EC2 instance—how are your containers running there?
- **Docker Desktop** is only needed on Windows/macOS because those OSes do not natively run a Linux kernel (Docker Desktop wraps a Linux VM + GUI around Docker).
- On **Ubuntu 24.04 EC2**, Linux containers share the host Linux kernel directly, so EC2 runs native **Docker Engine** (`docker-ce`, `docker-ce-cli`, `containerd.io`, and `docker-compose-plugin`) installed via `user_data.sh.tpl` and Ansible's `docker` role.

### Q2. What ports are you using in Docker containers both locally and in the EC2 instance?
Defined in [`docker-compose.yml`](../docker-compose.yml):
- **Backend (`openshelf-backend`)**: `5000:5000` (Express API and `/health` endpoint both locally and on EC2).
- **Frontend (`openshelf-frontend`)**:
  - `80:80` (Nginx HTTP — primary port on EC2, where `0.0.0.0/0` is open in the Security Group).
  - `3000:80` (Additional host mapping so **local Windows** users can open `http://localhost:3000` if port `80` is occupied by local Apache/XAMPP or IIS).

### Q3. Are you using a Volume?
- **Yes.** [`docker-compose.yml`](../docker-compose.yml) defines a named volume `uploads_data` (`driver: local`) mounted to `/app/uploads` inside `openshelf-backend`.
- It persists locally uploaded files/images across container restarts and rebuilds. (Primary user data lives in MongoDB Atlas and uploaded media in Cloudinary.)

### Q4. Are you downloading images on the EC2 instance? What images are you using, or did you make them yourself?
- **Both**:
  1. We **pull official lightweight base images** from Docker Hub: `node:20-alpine` (for building frontend/backend and running Node.js) and `nginx:1.27-alpine` (for serving the built frontend).
  2. We **build our own custom application images** on EC2 (`docker compose up -d --build`) using [`client/Dockerfile`](../client/Dockerfile) and [`server/Dockerfile`](../server/Dockerfile).

### Docker Add-On Questions
- **Why did you use multi-stage builds in `client/Dockerfile` and `server/Dockerfile`?**
  - Multi-stage builds keep `npm ci` build tools, source code, and `devDependencies` (`nodemon`, Vite) out of the final production image, shrinking image size and reducing attack surface.
- **How do you ensure the frontend starts only after the backend is ready?**
  - `openshelf-frontend` sets `depends_on: backend: condition: service_healthy`, and `openshelf-backend` runs a `HEALTHCHECK` calling `GET /health` (which returns `200` only after Express starts listening following MongoDB Atlas connection).
- **Why does Ansible generate `docker-compose.override.yml` on EC2?**
  - Vite bakes `VITE_API_URL` into the static JS bundle at **build time** (`ARG VITE_API_URL`). Locally it defaults to `http://localhost:5000`; on EC2, Ansible injects `VITE_API_URL: http://<EC2_PUBLIC_IP>:5000` cleanly without modifying the tracked `docker-compose.yml`.
- **What is the purpose of `.dockerignore`?**
  - Prevents copying `node_modules`, `.env*`, `dist`, `.git`, `uploads`, and logs into the Docker build context, speeding up builds and preventing secrets from leaking into image layers.

---

## 3. Ansible Viva Questions

### Q1. What is Ansible doing in this project?
Ansible automates full server configuration and deployment across three roles in [`devops/ansible/playbook.yml`](../devops/ansible/playbook.yml):
1. **`docker` role**: Installs official Docker CE + Compose plugin, starts/enables `docker` and `containerd`, adds `ubuntu` to the `docker` group.
2. **`openshelf` role**: Syncs app code to `/opt/openshelf`, renders `server/.env` (`0600`) from Ansible Vault, generates `docker-compose.override.yml`, builds and runs containers via `docker compose up -d --build`, creates/enables `openshelf.service` for reboot persistence, and verifies HTTP `200` on `:5000/health` and `:80/`.
3. **`nagios` role**: Installs Nagios Core + Apache2 + monitoring plugins, moves Apache to `:8080`, configures Basic Auth (`htpasswd`), adds `nagios` to the `docker` group, deploys custom scripts and `.cfg` files, fixes duplicate config conflicts, validates (`nagios4 -v`), and enables/starts `nagios4` and `apache2`.

### Q2. Have you installed Ansible on the EC2 instance or on your laptop?
- **On the laptop (WSL2 Ubuntu)**—the *control node*.
- Ansible is **agentless**: it connects to EC2 (*managed node*) over SSH and only requires Python 3 on EC2 (`ansible_python_interpreter=/usr/bin/python3`).

### Q3. What is it installing?
- **Host/Docker packages**: `ca-certificates`, `curl`, `gnupg`, `lsb-release`, `rsync`, `tar`, `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`.
- **Monitoring/Web packages**: `nagios4`, `nagios4-cgi`, `nagios4-core`, `monitoring-plugins`, `monitoring-plugins-basic`, `monitoring-plugins-standard`, `apache2`, `apache2-utils`.

### Q4. What have you mentioned in the `inventory.ini` file?
In [`devops/ansible/inventory.ini`](../devops/ansible/inventory.ini):
- Host group `[openshelf]` containing `openshelf_server` with:
  - `ansible_host=<EC2_PUBLIC_IP>`
  - `ansible_user=ubuntu`
  - `ansible_ssh_private_key_file=~/.ssh/openshelf-aws`
- Group variables `[openshelf:vars]` setting `ansible_python_interpreter=/usr/bin/python3`.

### Q5. What have you mentioned in the `playbook.yml` file?
[`devops/ansible/playbook.yml`](../devops/ansible/playbook.yml) defines:
- Play header: `hosts: openshelf`, `become: true`, `gather_facts: true`
- `vars_files`: loads `group_vars/all/vars.yml` and `group_vars/all/vault.yml` (falling back to `vault.example.yml`)
- `roles`: executes `docker` (tags: `docker`, `system`), `openshelf` (tags: `openshelf`, `app`, `deploy`), and `nagios` (tags: `nagios`, `monitoring`).

### Q6. What is `state: present` and `state: absent` in Ansible?
- **`state: present`**: Declaratively ensures a resource (package, file, user, repo, or cron entry) **exists / is installed**. If already present, Ansible skips making changes (idempotency).
- **`state: absent`**: Declaratively ensures a resource is **removed / uninstalled / deleted**.

### Q7. What is NRPE? What is CGI?
- **NRPE (*Nagios Remote Plugin Executor*)**: A daemon/agent installed on *remote* servers so a central Nagios server can execute local resource plugins (CPU, RAM, disk) across the network. *(In OpenShelf, Nagios runs directly on the EC2 host, so we execute local plugins directly without needing NRPE.)*
- **CGI (*Common Gateway Interface*)**: Standard protocol allowing Apache2 (`a2enmod cgi` + `nagios4-cgi`) to run compiled Nagios binaries (such as `status.cgi`, `extinfo.cgi`, `cmd.cgi` in `/usr/lib/cgi-bin/nagios4`) that read `/var/lib/nagios4/status.dat` and dynamically render the Nagios web UI.

### Q8. What is `mode: "0644"` and `mode: "0755"`?
Unix file permissions in octal (`Owner | Group | Others`, where `Read=4`, `Write=2`, `Execute=1`):
- **`0644`** (`rw-r--r--`): Owner can read & write; group and others can read only. Used for config files (`docker-compose.override.yml`, `openshelf.service`, `nagios/*.cfg`).
- **`0755`** (`rwxr-xr-x`): Owner can read, write, & execute; group and others can read & execute. Required for directories and executable scripts (`/usr/lib/nagios/plugins/*.sh`).
- *(Bonus: We also use `0600` for `server/.env` so only `ubuntu` can read API secrets, and `0640` for `/etc/nagios4/htpasswd.users` so only `root` and Apache's `www-data` group can read hashed Nagios passwords.)*

### Q9. What is `changed_when` (`changed_when: true` or `changed_when: false`)?
Overrides how Ansible decides whether a task should be reported as `changed` vs `ok`:
- **`changed_when: false`**: Used on read-only checks (`docker --version`, `nagios4 -v /etc/nagios4/nagios.cfg`) so they always report `ok` and don't trigger unnecessary handlers.
- **`changed_when: true`**: Forces Ansible to always mark the task `changed` (used when regenerating `/etc/nagios4/htpasswd.users`).
- **Conditional expression**: e.g., `changed_when: "'Enabling' in a2en_out.stdout"` or `'Created' in compose_output.stdout` preserves idempotency for `command` tasks.

### Q10. What is `failed_when: false` or `failed_when: true`?
Customizes the condition under which Ansible treats a task as failed:
- **`failed_when: false`**: Prevents a command's non-zero exit code from halting the playbook when harmless (e.g., `a2dissite 000-default.conf` or `a2enmod` if already disabled/enabled).
- **`failed_when: nagios_verify.rc != 0`** (or `failed_when: true`): Explicitly fails the playbook if an error condition is met (e.g., invalid Nagios syntax from `nagios4 -v`).

### Q11. What is `notify`?
- `notify: <Handler Name>` triggers a **handler** (defined in `roles/<role>/handlers/main.yml`) **only when the task reports `changed`**.
- Handlers run once at the end of the play even if notified multiple times—for example, updating any `.cfg` file or plugin notifies `Restart Nagios`, and updating `ports.conf` or `nagios.conf` notifies `Restart Apache`.

### Q12. Why did you use `loop` in the Ansible file? What are its benefits?
- In [`roles/nagios/tasks/main.yml`](../devops/ansible/roles/nagios/tasks/main.yml), `loop` iterates over lists of Apache commands, custom plugin scripts (`check_docker.sh`, `check_mem.sh`, `check_service.sh`), and Nagios config files (`templates.cfg`, `contacts.cfg`, `commands.cfg`, `openshelf_server.cfg`, `openshelf_services.cfg`).
- **Benefits**: Eliminates copy-paste code duplication (DRY), makes tasks concise and readable, and makes adding another plugin or config file a one-line change.

### Q13. Instead of using `loop` in Ansible, what else could you have done?
1. Written **separate individual tasks** for each file or module (`Copy check_docker.sh`, `Copy check_mem.sh`, `Copy check_service.sh`).
2. Copied the entire directory in one task (e.g., `copy` with a trailing slash `src: .../conf.d/`), though explicit `loop` gives fine-grained control over exact files and permissions.
3. Used the older legacy `with_items` keyword.

### Q14. Is Ansible deploying custom Nagios check plugins?
- **Yes.** `Deploy custom Nagios check plugins` copies `check_docker.sh`, `check_mem.sh`, and `check_service.sh` from `devops/nagios/plugins/` to `/usr/lib/nagios/plugins/` with `owner: root`, `mode: "0755"`, and notifies `Restart Nagios`.

### Q15. Explain `ansible.builtin.file`, `ansible.builtin.command`, `ansible.builtin.template`, and `ansible.builtin.apt`.
- **`ansible.builtin.file`**: Manages directories, files, symlinks, ownership (`owner`/`group`), and permissions (`mode`)—e.g., creating `/opt/openshelf` and securing `htpasswd.users`.
- **`ansible.builtin.command`**: Runs shell commands directly on the target host without a shell wrapper (`docker compose up -d`, `nagios4 -v`, `htpasswd`).
- **`ansible.builtin.template`**: Processes **Jinja2 (`.j2`)** files by substituting variables (`{{ server_port }}`, `{{ vault_mongodb_uri }}`, `{{ nagios_port }}`) and writing the rendered result to EC2 (`server.env`, `docker-compose.override.yml`, `openshelf.service`, `ports.conf`).
- **`ansible.builtin.apt`**: Manages Debian/Ubuntu APT packages (`state: present`, `update_cache: true`) idempotently.

### Ansible Add-On Questions
- **What is `ansible-vault`, and why do we use it?**
  - `ansible-vault` AES-256 encrypts sensitive files (`devops/ansible/group_vars/all/vault.yml`) containing MongoDB, Cloudinary, JWT, and Nagios passwords so secrets aren't stored in plaintext. Tasks writing secrets also use `no_log: true` so values aren't printed to terminal logs.
- **Why did you also pass `ANSIBLE_PIPELINING=False` on WSL2?**
  - Clearing stale SSH ControlMaster sockets (`rm -f ~/.ansible/cp/*`) and disabling pipelining avoids sudo privilege-escalation timeouts over high-latency connections.

---

## 4. Nagios Viva Questions

### Q1. What is Nagios used for in this project?
Nagios Core 4.4.6 continuously monitors the health, availability, and system capacity of the OpenShelf production EC2 server—covering web availability (`:80`), Express API health (`:5000/health`), Nginx port, Docker daemon, container health (`openshelf-frontend` & `openshelf-backend`), CPU load, RAM utilization, and root EBS disk space—and logs alerts to syslog via `logger`.

### Q2. Have you built custom plugins?
- **Yes**, **3 custom Bash plugins** stored in [`devops/nagios/plugins/`](../devops/nagios/plugins/):
  1. [`check_docker.sh`](../devops/nagios/plugins/check_docker.sh): Verifies Docker daemon responsiveness, container running state, and Docker internal healthcheck (`healthy`, `starting`, `unhealthy`).
  2. [`check_mem.sh`](../devops/nagios/plugins/check_mem.sh): Reads `/proc/meminfo` (`MemTotal`, `MemAvailable`), calculates used RAM %, enforces `-w`/`-c` thresholds, and outputs Nagios performance data (`| mem_used=...`).
  3. [`check_service.sh`](../devops/nagios/plugins/check_service.sh): Checks `systemctl is-active --quiet <service>` for host systemd services (`docker`).

### Q3. How many plugins have you used? How many are built-in and how many are custom?
- **Custom plugins built**: **3** (`check_docker.sh`, `check_mem.sh`, `check_service.sh`).
- **Built-in `monitoring-plugins` used by OpenShelf checks**: **4** (`check_http`, `check_tcp`, `check_load`, `check_disk`), plus **5** additional built-in plugins active on the default `localhost` checks (`check_ping`, `check_users`, `check_procs`, `check_swap`, `check_ssh`).

### Q4. How many services are you monitoring?
- **9 OpenShelf-specific services** on `openshelf-server` (in [`openshelf_services.cfg`](../devops/nagios/conf.d/openshelf_services.cfg)):
  1. `OpenShelf Website Availability` (`check_http -p 80`)
  2. `Backend API Health Endpoint` (`check_http -p 5000 -u /health -s ok`)
  3. `Nginx Web Server Port` (`check_tcp -p 80`)
  4. `Docker Daemon Service` (`check_service.sh docker`)
  5. `Frontend Container - openshelf-frontend` (`check_docker.sh openshelf-frontend`)
  6. `Backend Container - openshelf-backend` (`check_docker.sh openshelf-backend`)
  7. `CPU Load Average` (`check_load`)
  8. `Memory Utilization` (`check_mem.sh`)
  9. `Root Disk Space Utilization` (`check_disk /`)
- Plus **8 default local host services** on `localhost` (`/etc/nagios4/objects/localhost.cfg`) = **17 total services across 2 hosts** (`nagios4 -v` reports `Checked 17 services`).

### Q5. What are `0`, `1`, `2`, and `3` in Nagios?
Standard Nagios plugin exit codes:
- **`0` = `OK`**: Service/host is healthy and within thresholds.
- **`1` = `WARNING`**: Soft/early threshold exceeded (e.g., RAM ≥ 80% or container `starting`).
- **`2` = `CRITICAL`**: Severe failure or critical threshold exceeded (e.g., container stopped, `/health` down, RAM ≥ 90%).
- **`3` = `UNKNOWN`**: Invalid plugin arguments, syntax error, or inability to read target metric.

### Q6. How did you create those custom plugins? What do you need to mention/include in a custom plugin?
Every custom Nagios plugin must follow the **Nagios Plugin Development Guidelines**:
1. Executable permissions (`chmod 0755`) and a valid shebang (`#!/bin/bash`).
2. Argument validation (e.g., `getopts` for `-w`/`-c` in `check_mem.sh`, exiting `3` if missing).
3. One-line human-readable **status output to `stdout`** prefixed with `OK -`, `WARNING -`, `CRITICAL -`, or `UNKNOWN -`, optionally followed by `| perfdata`.
4. Exact **Nagios exit code** (`exit 0`, `1`, `2`, or `3`).
5. Required system permissions for the non-root `nagios` user (e.g., adding `nagios` to the `docker` group so `check_docker.sh` can run `docker inspect`).

### Q7. What is the workflow of creating and implementing a custom plugin?
1. **Write & test locally**: Create the script (e.g., `devops/nagios/plugins/check_mem.sh`) returning `0/1/2/3`.
2. **Deploy via Ansible**: Copy to `/usr/lib/nagios/plugins/` with mode `0755`, and grant needed permissions (e.g., `nagios` in `docker` group).
3. **Define command object**: Map a `command_name` to the script path and `$ARG1$`/`$ARG2$` in [`commands.cfg`](../devops/nagios/conf.d/commands.cfg).
4. **Define service object**: Reference `check_command <name>!<args>` inside [`openshelf_services.cfg`](../devops/nagios/conf.d/openshelf_services.cfg).
5. **Test as `nagios` user & validate**:
   ```bash
   sudo -u nagios /usr/lib/nagios/plugins/check_docker.sh openshelf-backend
   sudo nagios4 -v /etc/nagios4/nagios.cfg
   ```
6. **Restart Nagios** (`systemctl restart nagios4`) and verify green `OK` status in the web UI.

### Q8. What are `-w`, `-c`, `-p`, and `-H`?
Standard Nagios plugin CLI flags:
- **`-w`**: **Warning threshold** (triggers exit code `1` / yellow warning — e.g., `-w 80` in `check_mem.sh` or `-w 20%` free in `check_disk`).
- **`-c`**: **Critical threshold** (triggers exit code `2` / red critical — e.g., `-c 90` in `check_mem.sh` or `-c 10%` free in `check_disk`).
- **`-p`**: **Port** in `check_http`/`check_tcp` (e.g., `-p 80`, `-p 5000`) OR **partition/mount path** in `check_disk` (e.g., `-p /`).
- **`-H`**: **Host / IP address** to probe (e.g., `-H localhost` in `check_http` and `check_tcp`).
- *(Also used in `check_http`: `-u /health` for URI path and `-s ok` for expected response substring.)*

### Q9. What are `w, u, c, r, f`?
Notification options configured on contacts/services ([`contacts.cfg`](../devops/nagios/conf.d/contacts.cfg)):
- **`w`**: Send notifications on **Warning** state.
- **`u`**: Send notifications on **Unknown** state (for services) or **Unreachable** state (for hosts).
- **`c`**: Send notifications on **Critical** state.
- **`r`**: Send notifications on **Recovery** (`OK` / `UP` after a problem).
- **`f`**: Send notifications when **Flapping** starts/stops (rapid state oscillation).
- *(For hosts in `host_notification_options d,u,r,f`, **`d`** stands for **Down**.)*

### Nagios Add-On Questions
- **Why did you move Apache to port `8080` instead of default port `80`?**
  - Port `80` is dedicated exclusively to OpenShelf's `openshelf-frontend` Docker container. Running Apache on `:80` would cause a port bind conflict.
- **How is the Nagios web UI secured against unauthorized access?**
  - **Dual-layer security**: AWS Security Group (`openshelf-dev-sg`) restricts port `8080` to `var.my_public_ip/32`, and Apache enforces HTTP Basic Authentication against `/etc/nagios4/htpasswd.users` (`0640`).
- **Why did Nagios fail with `"Error: Could not read host and service status information!"` if `nagios4` wasn't running, and how did you resolve config conflicts?**
  - Nagios writes live state to `/var/lib/nagios4/status.dat` only while `nagios4.service` is active. We fixed duplicate conflicts between `/etc/nagios4/conf.d/` and `/etc/nagios4/objects/` by renaming custom templates (`openshelf-*`), replacing disallowed parentheses `(...)` in service descriptions, disabling `objects/contacts.cfg`, pruning the 4 duplicate commands from `objects/commands.cfg`, ordering `conf.d` after `objects/`, and enabling `nagios4.service` on boot.

---

## 5. End-to-End Integration & Security Add-On Questions

1. **What happens step-by-step when you stop and restart the EC2 instance?**
   - Stopping pauses compute charges while preserving `/opt/openshelf`, Docker images, systemd units, and `/etc/nagios4/`.
   - On restart, `docker`, `openshelf.service`, `nagios4.service`, and `apache2.service` boot automatically, **but AWS assigns EC2 a new public IP**. You update `my_public_ip` (if your home IP changed) with `terraform apply`, update `inventory.ini`, and re-run Ansible so `openshelf-frontend` rebuilds with the new `VITE_API_URL`.
2. **Where are secrets stored at every stage of the pipeline?**
   - **Git repo**: Zero secrets (`.gitignore` excludes `.env`, `vault.yml`, `*.tfstate*`, `terraform.tfvars`).
   - **Control node**: Encrypted in `vault.yml` via `ansible-vault`; SSH private key in `~/.ssh/openshelf-aws` (`0600`).
   - **EC2 runtime**: `/opt/openshelf/server/.env` (`0600`) and `/etc/nagios4/htpasswd.users` (`0640`).
3. **Why did you include `http://localhost:3000` locally when EC2 runs on port `80`?**
   - Windows hosts often run local Apache (XAMPP) or IIS on port `80`. Mapping `"3000:80"` alongside `"80:80"` in `docker-compose.yml` guarantees local access at `http://localhost:3000` without touching production behavior on EC2.
