# OpenShelf – System Architecture

This document describes the application, container, cloud network, and monitoring architecture of **OpenShelf**, covering both local Docker execution and AWS EC2 production deployment.

---

## 1. High-Level Architecture Overview

OpenShelf is a containerized full-stack e-book platform running on **AWS EC2 (Ubuntu 24.04 LTS)** inside a single-tier public VPC, orchestrated with **Docker Compose**, provisioned by **Terraform**, configured by **Ansible**, and monitored natively by **Nagios Core 4.x**.

```mermaid
flowchart TB
    User["End User Browser"] -->|HTTP :80| SG
    Operator["Operator Workstation (WSL2 / Browser)"] -->|SSH :22 (my_public_ip)| SG
    Operator -->|HTTP :8080 (my_public_ip + Basic Auth)| SG

    subgraph AWS["AWS Region: ap-southeast-2 (Sydney)"]
        subgraph VPC["VPC 10.0.0.0/16 (openshelf-dev)"]
            IGW["Internet Gateway"]
            subgraph Subnet["Public Subnet 10.0.1.0/24 (ap-southeast-2a)"]
                SG["Security Group: openshelf-dev-sg"]
                subgraph EC2["EC2 Instance: openshelf-dev-server (Ubuntu 24.04 LTS)"]
                    subgraph Docker["Docker Engine & Compose (openshelf.service)"]
                        FE["openshelf-frontend\nNginx 1.27 Alpine + React 19 SPA\nPort 80 -> 80"]
                        BE["openshelf-backend\nNode 20 Alpine + Express 5 API\nPort 5000 -> 5000"]
                        VOL[("Docker Volume\nuploads_data -> /app/uploads")]
                        FE ---|bridge: openshelf-net| BE
                        BE --- VOL
                    end
                    subgraph Monitoring["Native Host Monitoring"]
                        APACHE["Apache2 (:8080)\nhtpasswd Basic Auth"]
                        NAGIOS["Nagios Core 4.4.6\n(nagios4.service)"]
                        APACHE --> NAGIOS
                        NAGIOS -->|HTTP :80, TCP :80| FE
                        NAGIOS -->|HTTP :5000/health| BE
                        NAGIOS -->|docker inspect (docker group)| Docker
                    end
                end
            end
            IGW --- Subnet
        end
    end

    BE -->|Mongoose ODM (MONGODB_URI)| ATLAS[("MongoDB Atlas\nCloud Database")]
    BE -->|Cloudinary SDK| CLOUD[("Cloudinary\nMedia Storage")]
```

---

## 2. Technology Stack & Components

### Application Tier

| Component | Technology | Source Directory | Runtime / Port |
|---|---|---|---|
| **Frontend (SPA)** | React 19, Vite 7, Tailwind CSS v4, React Router v7, Axios | [`client/`](../client/) | Nginx `1.27-alpine` on container port `80` (host `80`; also `3000` locally) |
| **Backend (API)** | Node.js 20, Express 5, Mongoose 8, JWT, Bcryptjs, Multer | [`server/`](../server/) | Non-root `appuser` (`node:20-alpine`) on port `5000` |
| **Database** | MongoDB Atlas (external managed cluster) | Configured via `MONGODB_URI` | Outbound TLS connection from `openshelf-backend` |
| **Object Storage** | Cloudinary + local fallback volume (`uploads_data`) | Configured via `CLOUDINARY_*` | Outbound HTTPS from `openshelf-backend` |

### Infrastructure & Operations Tier

| Layer | Tool / Service | Location | Responsibility |
|---|---|---|---|
| **Containers** | Docker Engine + Docker Compose v2 | [`docker-compose.yml`](../docker-compose.yml) | Builds and runs `openshelf-frontend` and `openshelf-backend` |
| **IaC** | Terraform (`>= 1.17.0`, AWS provider `~> 5.0`) | [`devops/terraform/`](../devops/terraform/) | Provisions VPC, subnet, IGW, route table, SG, key pair, EC2 |
| **Automation** | Ansible | [`devops/ansible/`](../devops/ansible/) | Installs Docker, deploys app & secrets, registers systemd units, sets up Nagios |
| **Monitoring** | Nagios Core 4.4.6 + Apache2 | [`devops/nagios/`](../devops/nagios/) | Monitors HTTP, `/health`, Docker containers, CPU, RAM, and disk |

---

## 3. Container & Build Architecture

### Frontend Container (`openshelf-frontend`)
Defined in [`client/Dockerfile`](../client/Dockerfile) using a **two-stage build**:
1. **Builder stage (`node:20-alpine`)**: Installs dependencies with `npm ci`, injects `ARG VITE_API_URL` (default `http://localhost:5000` locally; overridden to `http://<EC2_PUBLIC_IP>:5000` on EC2 via Ansible's `docker-compose.override.yml`), and runs `npm run build`.
2. **Runner stage (`nginx:1.27-alpine`)**: Copies `/app/dist` into `/usr/share/nginx/html` and applies [`client/nginx.conf`](../client/nginx.conf), which configures:
   - Long-lived static asset caching (`expires 1y`)
   - SPA fallback routing (`try_files $uri $uri/ /index.html;`)
   - Security headers (`X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`)
   - Gzip compression and container healthcheck (`wget -qO- http://127.0.0.1:80`).

### Backend Container (`openshelf-backend`)
Defined in [`server/Dockerfile`](../server/Dockerfile) using a **two-stage build**:
1. **Deps stage (`node:20-alpine`)**: Installs production-only packages via `npm ci --omit=dev`.
2. **Runner stage (`node:20-alpine`)**: Creates a dedicated non-root system user (`appuser` in `appgroup`), sets ownership on `/app` and `/app/uploads`, exposes port `5000`, and defines a Docker healthcheck against `GET /health`.

### Compose Orchestration (`docker-compose.yml`)
- **Network**: Dedicated bridge network `openshelf-net`.
- **Startup ordering**: `openshelf-frontend` uses `depends_on: backend: condition: service_healthy` so the UI only starts after Express connects to MongoDB Atlas and passes `GET /health`.
- **Persistence**: Named volume `uploads_data` mounted to `/app/uploads`.
- **Local port mapping**: Maps `"80:80"` and `"3000:80"` so Windows hosts with port `80` occupied (e.g., local Apache/XAMPP) can access the frontend at `http://localhost:3000`.

---

## 4. Cloud Network & Security Boundaries

### AWS Network Design (`devops/terraform/resources.tf`)
- **Region / AZ**: `ap-southeast-2` / `ap-southeast-2a`.
- **VPC**: `10.0.0.0/16` with DNS support and DNS hostnames enabled.
- **Public Subnet**: `10.0.1.0/24` with `map_public_ip_on_launch = true` routed to an Internet Gateway (`0.0.0.0/0`). No NAT Gateway or Load Balancer is created to keep the setup cost-conscious.

### Security Group (`openshelf-dev-sg`) & Host Port Allocation

| Port | Protocol | Allowed Source | Service | Security Controls |
|---|---|---|---|---|
| `22` | TCP | `var.my_public_ip` (`/32`) | OpenSSH | Key-based auth only (`~/.ssh/openshelf-aws`), operator IP CIDR |
| `80` | TCP | `0.0.0.0/0` | `openshelf-frontend` (Nginx) | Dedicated to OpenShelf web UI |
| `443` | TCP | `0.0.0.0/0` | HTTPS (reserved for TLS) | Open in SG for future SSL termination |
| `8080` | TCP | `var.my_public_ip` (`/32`) | Apache2 → Nagios Core | Dual-layer protection: SG CIDR + HTTP Basic Auth (`htpasswd.users`) |
| `5000` | TCP | Host / `localhost` | `openshelf-backend` | Checked locally on host by Docker & Nagios (`/health`) |
| All Egress | All | `0.0.0.0/0` | Outbound traffic | Needed for `apt`, Docker Hub, MongoDB Atlas, Cloudinary |

### Instance Hardening
- **IMDSv2 enforced**: `http_tokens = "required"` (`http_put_response_hop_limit = 1`) blocks token-less IMDSv1 metadata queries.
- **Encrypted Storage**: Root `gp3` EBS volume (`20 GiB`) is encrypted at rest (`encrypted = true`).
- **Least-Privilege Runtime**: Backend runs as non-root `appuser`; `nagios` user is scoped to `nagios` and `docker` groups solely for `docker inspect` monitoring checks.

---

## 5. Boot & Process Lifecycle on EC2

Systemd guarantees that both the application and monitoring recover automatically across EC2 reboots or stop/start cycles:

| Systemd Service | Purpose | Dependencies |
|---|---|---|
| `docker.service` | Container runtime daemon | Network |
| `openshelf.service` | Runs `docker compose up -d --remove-orphans` in `/opt/openshelf` | `After=docker.service network-online.target` |
| `nagios4.service` | Core monitoring scheduler writing `/var/lib/nagios4/status.dat` | Multi-user target |
| `apache2.service` | Serves Nagios Web UI and CGIs on `:8080` | Multi-user target |

---

## Related Documentation

- [DevOps End-to-End Workflow](./devops-workflow.md)
- [Terraform Workflow](./terraform-workflow.md)
- [Ansible Workflow](./ansible-workflow.md)
- [Nagios Workflow](./nagios-workflow.md)
