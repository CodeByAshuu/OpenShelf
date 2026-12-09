# OpenShelf – Docker Workflow

This document explains **how Docker and Docker Compose work in OpenShelf**, how the frontend and backend images are built and isolated, how containers communicate and persist data, and how the same setup operates locally and on AWS EC2.

---

## 1. Purpose & Function of Docker in OpenShelf

Docker packages the OpenShelf frontend and backend with exact runtime dependencies so the application runs identically on a developer's laptop (Docker Desktop) and in production (Ubuntu 24.04 on AWS EC2):

- **Deterministic builds**: Pins `node:20-alpine` and `nginx:1.27-alpine` base images and installs exact lockfile dependencies (`npm ci`).
- **Lightweight multi-stage images**: Separates build tools (`npm ci`, Vite bundler, `devDependencies`) from the final runtime containers.
- **Process & network isolation**: Frontend and backend run in separate containers connected via an isolated Docker bridge network (`openshelf-net`).
- **Security hardening**: Backend runs as a non-root user (`appuser`), secrets stay in `server/.env` (excluded from images via `.dockerignore`), and Nginx adds HTTP security headers.
- **Automated health & dependency ordering**: Docker monitors `/health` on the backend and port `80` on the frontend, ensuring the frontend waits until the backend and MongoDB Atlas connection are healthy.

---

## 2. Docker Files & Configuration Layout

| File | Scope | Role |
|---|---|---|
| [`docker-compose.yml`](../docker-compose.yml) | Stack orchestration | Defines `backend` and `frontend` services, ports, `openshelf-net`, `uploads_data` volume, and healthcheck ordering |
| [`server/Dockerfile`](../server/Dockerfile) | Backend image | Multi-stage `node:20-alpine` build running Express API as non-root `appuser` on port `5000` |
| [`client/Dockerfile`](../client/Dockerfile) | Frontend image | Multi-stage `node:20-alpine` (Vite build) → `nginx:1.27-alpine` static web server on port `80` |
| [`client/nginx.conf`](../client/nginx.conf) | Web server config | Serves React SPA (`try_files`), sets static caching, security headers, and gzip |
| [`.dockerignore`](../.dockerignore) | Root build exclusion | Excludes `node_modules`, `.env*`, `dist`, `.git`, logs |
| [`server/.dockerignore`](../server/.dockerignore) | Backend build context | Excludes `node_modules`, `.env*`, `uploads`, logs |
| [`client/.dockerignore`](../client/.dockerignore) | Frontend build context | Excludes `node_modules`, `.env*`, `dist`, logs |
| [`docker-compose.override.yml.j2`](../devops/ansible/roles/openshelf/templates/docker-compose.override.yml.j2) | EC2 override (Ansible) | Injects `VITE_API_URL: http://<EC2_PUBLIC_IP>:5000` at build time without editing `docker-compose.yml` |

---

## 3. Container Architecture & Startup Sequence

```mermaid
flowchart TB
    Browser["User Browser"] -->|":80 (EC2/Local) or :3000 (Local Windows)"| FE
    Browser -->|"API requests to VITE_API_URL (:5000)"| BE

    subgraph Compose["Docker Compose Stack (openshelf-net bridge)"]
        BE["openshelf-backend\nnode:20-alpine (non-root appuser)\nPort 5000:5000\nenv_file: ./server/.env"]
        FE["openshelf-frontend\nnginx:1.27-alpine\nPorts 80:80, 3000:80"]
        VOL[("uploads_data volume\n/app/uploads")]
        BE --- VOL
        FE -->|"depends_on:\ncondition: service_healthy"| BE
    end

    BE -->|"Mongoose TLS (MONGODB_URI)"| ATLAS[("MongoDB Atlas")]
    BE -->|"HTTPS (CLOUDINARY_*)"| CLOUD[("Cloudinary")]
```

### Startup Order
1. `openshelf-backend` starts `node server.js`, loads variables from `./server/.env`, and connects to **MongoDB Atlas**.
2. Once connected, Express listens on port `5000` and responds `200 {"status":"ok"}` on `GET /health`.
3. Docker's `healthcheck` probes `wget -qO- http://localhost:5000/health` every `30s` (with `start_period: 20s`).
4. Once `openshelf-backend` transitions to **`healthy`**, Compose starts `openshelf-frontend`.
5. `openshelf-frontend` serves the compiled React bundle via Nginx on container port `80` and runs its own healthcheck against `http://127.0.0.1:80`.

---

## 4. How Each Image Is Built

### Backend Image (`openshelf-backend` — `server/Dockerfile`)
1. **Stage 1 (`deps`)**:
   - Starts from `node:20-alpine`.
   - Copies `package.json` and `package-lock.json*` and runs `npm ci --omit=dev` so development tools (like `nodemon`) are excluded.
2. **Stage 2 (`runner`)**:
   - Creates system group `appgroup` and non-root user `appuser`.
   - Copies only production `node_modules` from `deps` and backend source files (`server/.dockerignore` keeps `.env` and local `uploads` out of the image).
   - Creates `/app/uploads` and grants ownership to `appuser:appgroup`.
   - Switches to `USER appuser`, exposes port `5000`, defines `HEALTHCHECK`, and launches `node server.js`.

### Frontend Image (`openshelf-frontend` — `client/Dockerfile` + `client/nginx.conf`)
1. **Stage 1 (`builder`)**:
   - Starts from `node:20-alpine`, installs dependencies via `npm ci`.
   - Accepts build-time argument `ARG VITE_API_URL=http://localhost:5000` and sets `ENV VITE_API_URL=$VITE_API_URL`.
   - Runs `npm run build` so Vite bakes `VITE_API_URL` directly into the static JS assets in `/app/dist`.
2. **Stage 2 (`runner`)**:
   - Uses `nginx:1.27-alpine` (~zero Node.js footprint in production).
   - Replaces default Nginx config with `client/nginx.conf`, which:
     - Listens on IPv4 (`listen 80;`) and IPv6 (`listen [::]:80;`).
     - Caches static assets (`js`, `css`, images, fonts) for `1y` with `Cache-Control: public, immutable`.
     - Routes all SPA paths to `/index.html` (`try_files $uri $uri/ /index.html;`).
     - Enables `gzip` compression and sets `X-Content-Type-Options`, `X-Frame-Options`, and `X-XSS-Protection`.
   - Copies `/app/dist` into `/usr/share/nginx/html`, runs a `HEALTHCHECK` on `http://127.0.0.1:80`, and runs `nginx -g "daemon off;"`.

---

## 5. Orchestration Features in `docker-compose.yml`

| Feature | Setting | Function |
|---|---|---|
| **Restart Policy** | `restart: unless-stopped` | Automatically restarts crashed containers or brings them back after Docker/EC2 reboots unless manually stopped |
| **Secret Injection** | `env_file: ./server/.env` | Injects `PORT`, `JWT_SECRET`, `MONGODB_URI`, and `CLOUDINARY_*` at runtime without baking secrets into images |
| **Port Mapping** | Backend `5000:5000`<br>Frontend `80:80`, `3000:80` | Exposes API on `5000`; exposes UI on `80` (EC2/standard) and `3000` (avoids local Windows Apache/IIS conflicts on port `80`) |
| **Persistence** | `uploads_data:/app/uploads` | Preserves locally uploaded files across container rebuilds/restarts |
| **Networking** | `openshelf-net` (`bridge`) | Isolates inter-container communication and DNS resolution (`backend`, `frontend`) |

---

## 6. Local vs. AWS EC2 Execution

| Aspect | Local (Docker Desktop / WSL) | AWS EC2 Production (via Ansible) |
|---|---|---|
| **`VITE_API_URL`** | `http://localhost:5000` (from `docker-compose.yml`) | `http://<EC2_PUBLIC_IP>:5000` (via `docker-compose.override.yml`) |
| **Backend `.env`** | Local `./server/.env` | Rendered to `/opt/openshelf/server/.env` (`0600`) from Ansible Vault |
| **Frontend URL** | `http://localhost:3000` (or `:80`) | `http://<EC2_PUBLIC_IP>/` |
| **Boot Persistence** | Docker Desktop auto-start + `unless-stopped` | `openshelf.service` (`systemd`) runs `docker compose up -d --remove-orphans` after `docker.service` |
| **Nagios Visibility** | — | Nagios `check_docker.sh` inspects `openshelf-frontend` & `openshelf-backend` health |

> **Important**: Because Vite embeds `VITE_API_URL` during `npm run build`, changing the EC2 public IP requires rebuilding `openshelf-frontend` (`docker compose up -d --build` or re-running the Ansible `openshelf` role).

---

## 7. Standard Docker Commands & Workflow

Run from the project root (`Ebook/` locally, or `/opt/openshelf` on EC2):

### Build and Start Containers
```bash
docker compose up -d --build
```

### Check Container Status & Healthchecks
```bash
docker compose ps
```
Expected status for both `openshelf-backend` and `openshelf-frontend`: `Up ... (healthy)`.

### Inspect Logs
```bash
# Follow all logs
docker compose logs -f

# Backend logs only (e.g., MongoDB connection checks)
docker compose logs -f backend
```

### Test Endpoints Directly
```bash
# Backend healthcheck
curl http://localhost:5000/health

# Frontend availability
curl -I http://localhost:3000/
```

### Rebuild Only One Service (e.g., After Updating `VITE_API_URL`)
```bash
docker compose up -d --build frontend
```

### Stop Containers
```bash
# Stop and remove containers & network (preserves uploads_data volume)
docker compose down

# Stop and ALSO wipe named volumes (destructive to uploads_data)
docker compose down -v
```

---

## 8. Common Docker Issues & Fixes

- **Localhost port `80` shows Apache/XAMPP instead of OpenShelf**: Use **`http://localhost:3000`**, mapped via `"3000:80"` in `docker-compose.yml`.
- **`openshelf-frontend` stays in `Created` state**: `openshelf-backend` has not passed `/health` yet. Check `docker compose logs backend` for invalid `MONGODB_URI` or MongoDB Atlas IP Access List blocks.
- **Frontend on EC2 calls an old IP after server restart**: Re-run Ansible (`--tags openshelf`) or regenerate `docker-compose.override.yml` and run `docker compose up -d --build frontend`.
- **Docker permission denied for non-root users (`ubuntu` / `nagios`)**: Ensure the user belongs to the `docker` group (`sudo usermod -aG docker <user>`).

---

## Related Documentation

- [System Architecture](./system-architecture.md)
- [DevOps Workflow](./devops-workflow.md)
- [Terraform Workflow](./terraform-workflow.md)
- [Ansible Workflow](./ansible-workflow.md)
- [Nagios Workflow](./nagios-workflow.md)
