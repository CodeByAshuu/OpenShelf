# OpenShelf – Nagios Monitoring Workflow

This document explains how **Nagios Core 4.4.6** and its custom plugins monitor OpenShelf on the EC2 host, how Ansible deploys and validates the configuration, and how alerts and troubleshooting work.

---

## 1. Monitoring Architecture

Nagios runs natively on the Ubuntu 24.04 EC2 instance and serves its web dashboard through **Apache2 on port `8080`**, leaving port **`80`** exclusively for OpenShelf's `openshelf-frontend` Nginx container.

```mermaid
flowchart LR
    OP["Operator Browser\n(my_public_ip only)"] -->|"HTTP :8080/nagios4/\nhtpasswd Basic Auth"| APACHE["Apache2 (:8080)\nnagios.conf + nagios4-cgi"]
    APACHE -->|"Reads /var/lib/nagios4/status.dat"| NAGIOS["Nagios Core 4.4.6\n(nagios4.service)"]
    NAGIOS -->|"HTTP :80 & TCP :80"| FE["openshelf-frontend"]
    NAGIOS -->|"HTTP :5000/health ('ok')"| BE["openshelf-backend"]
    NAGIOS -->|"check_docker.sh (docker group)"| DOCK["Docker Socket"]
    NAGIOS -->|"check_service.sh docker"| SYSD["systemd"]
    NAGIOS -->|"check_load, check_mem.sh, check_disk"| HOST["EC2 Host Resources"]
    NAGIOS -->|"Alerts -> logger"| SYSLOG["System Journal\n(journalctl)"]
```

---

## 2. File Layout (`devops/nagios/` → EC2 `/etc/nagios4/`)

| Repository Path | Destination on EC2 | Purpose |
|---|---|---|
| [`conf.d/templates.cfg`](../devops/nagios/conf.d/templates.cfg) | `/etc/nagios4/conf.d/templates.cfg` | Custom host/service templates (`openshelf-generic-host`, `openshelf-linux-server`, `openshelf-generic-service`) |
| [`conf.d/contacts.cfg`](../devops/nagios/conf.d/contacts.cfg) | `/etc/nagios4/conf.d/contacts.cfg` | `nagiosadmin` contact (`admin@openshelf.local`) and `admins` contactgroup (`24x7`) |
| [`conf.d/commands.cfg`](../devops/nagios/conf.d/commands.cfg) | `/etc/nagios4/conf.d/commands.cfg` | Check commands (`check_http_port`, `check_http_health`, `check_docker_container`, etc.) & logger alert commands |
| [`conf.d/openshelf_server.cfg`](../devops/nagios/conf.d/openshelf_server.cfg) | `/etc/nagios4/conf.d/openshelf_server.cfg` | Host definition `openshelf-server` (`127.0.0.1`, `use openshelf-linux-server`) |
| [`conf.d/openshelf_services.cfg`](../devops/nagios/conf.d/openshelf_services.cfg) | `/etc/nagios4/conf.d/openshelf_services.cfg` | All 9 OpenShelf host/application/container/resource service checks |
| [`plugins/check_docker.sh`](../devops/nagios/plugins/check_docker.sh) | `/usr/lib/nagios/plugins/check_docker.sh` | Inspects Docker daemon, container `State.Status`, and internal `State.Health.Status` |
| [`plugins/check_mem.sh`](../devops/nagios/plugins/check_mem.sh) | `/usr/lib/nagios/plugins/check_mem.sh` | Computes memory usage % from `/proc/meminfo` with Nagios perfdata |
| [`plugins/check_service.sh`](../devops/nagios/plugins/check_service.sh) | `/usr/lib/nagios/plugins/check_service.sh` | Verifies `systemctl is-active --quiet <service>` |

---

## 3. Monitored Services & Thresholds (`openshelf-server`)

All 9 OpenShelf service definitions in [`openshelf_services.cfg`](../devops/nagios/conf.d/openshelf_services.cfg) inherit from `openshelf-generic-service`:

| Service Description | Command | Warning Threshold | Critical Threshold | Interval |
|---|---|---|---|---|
| **OpenShelf Website Availability** | `check_http -H localhost -p 80` | Non-2xx/3xx HTTP status | Connection refused / timeout | 3 min |
| **Backend API Health Endpoint** | `check_http -H localhost -p 5000 -u /health -s ok` | Non-200 HTTP status | Missing `"ok"` / unreachable | 3 min |
| **Nginx Web Server Port** | `check_tcp -H localhost -p 80` | — | Port `:80` unreachable | 3 min |
| **Docker Daemon Service** | `check_service.sh docker` | — | `docker` systemd service inactive | 5 min |
| **Frontend Container - openshelf-frontend** | `check_docker.sh openshelf-frontend` | Health status `starting` | Stopped / missing / unhealthy | 3 min |
| **Backend Container - openshelf-backend** | `check_docker.sh openshelf-backend` | Health status `starting` | Stopped / missing / unhealthy | 3 min |
| **CPU Load Average** | `check_load -w 5.0,4.0,3.0 -c 10.0,8.0,6.0` | `5.0, 4.0, 3.0` | `10.0, 8.0, 6.0` | 5 min |
| **Memory Utilization** | `check_mem.sh -w 80 -c 90` | ≥ `80%` RAM used | ≥ `90%` RAM used | 5 min |
| **Root Disk Space Utilization** | `check_disk -w 20% -c 10% -p /` | `< 20%` free on `/` | `< 10%` free on `/` | 10 min |

Default Nagios monitoring for `localhost` (from `/etc/nagios4/objects/localhost.cfg`, `timeperiods.cfg`, and `templates.cfg`) also remains active alongside `openshelf-server`.

---

## 4. Configuration Integration & Conflict Prevention

The Ansible role [`roles/nagios/tasks/main.yml`](../devops/ansible/roles/nagios/tasks/main.yml) ensures Ubuntu's default Nagios package files and OpenShelf's custom files coexist cleanly:
1. **Apache Port & Auth**: Configures `/etc/apache2/ports.conf` (`Listen 8080`), deploys `nagios.conf` VirtualHost, disables `000-default.conf`, enables `cgi`/`rewrite`/`authz_groupfile`/`nagios4-cgi`, and writes `/etc/nagios4/htpasswd.users` (`0640`, group `www-data`).
2. **Docker Permissions**: Adds `nagios` user to the `docker` group so `check_docker.sh` can inspect containers without `sudo`.
3. **Unique Template Naming**: `devops/nagios/conf.d/templates.cfg` defines `openshelf-generic-host`, `openshelf-linux-server`, and `openshelf-generic-service` so `/etc/nagios4/objects/templates.cfg` (which provides `local-service` for `localhost.cfg`) stays loaded without duplicate errors.
4. **Object Naming Compliance**: Service descriptions use hyphens (`Frontend Container - openshelf-frontend`) instead of parentheses `(...)` because `illegal_object_name_chars` in `/etc/nagios4/nagios.cfg` forbids `(` and `)`.
5. **Reproducible `nagios.cfg` & `objects/` Hygiene**:
   - Comments out `cfg_file=/etc/nagios4/objects/contacts.cfg` (superseded by `conf.d/contacts.cfg`).
   - Orders `cfg_dir=/etc/nagios4/conf.d` after `/etc/nagios4/objects/localhost.cfg` so `timeperiods.cfg` (`24x7`) and default templates load first.
   - Removes the 4 duplicate command blocks (`notify-host-by-email`, `notify-service-by-email`, `check_local_disk`, `check_local_load`) from `/etc/nagios4/objects/commands.cfg` while keeping `check_local_procs`, `check_local_users`, and `check_local_swap`.
6. **Pre-Flight Check & Service Enablement**: Runs `nagios4 -v /etc/nagios4/nagios.cfg` (fails Ansible if any error exists), then enables and starts `nagios4` and `apache2`.

---

## 5. Alerting Workflow

Notification commands in [`conf.d/commands.cfg`](../devops/nagios/conf.d/commands.cfg) pipe host and service alerts into Linux syslog via `/usr/bin/logger`:
- **Host alerts**: `journalctl -t nagios-host-alert`
- **Service alerts**: `journalctl -t nagios-service-alert`

Alerts trigger on `w,u,c,r,f` for services and `d,u,r,f` for hosts under the `24x7` timeperiod.

---

## 6. Deployment, Verification & Troubleshooting

### Deploy or Update Nagios Only
```bash
cd "/mnt/c/Users/ASUS/Documents/PROJECTS/2 Ongoing Projects/Ebook/devops/ansible"
export ANSIBLE_CONFIG=ansible.cfg
rm -f ~/.ansible/cp/*
ANSIBLE_PIPELINING=False ansible-playbook -i inventory.ini playbook.yml --tags nagios
```

### Verification Commands on EC2
```bash
# 1. Validate Nagios config (must report 0 errors, 0 warnings)
sudo nagios4 -v /etc/nagios4/nagios.cfg

# 2. Verify services are active and enabled on boot
sudo systemctl status nagios4 apache2 --no-pager
sudo systemctl is-enabled nagios4

# 3. Verify live status file exists
ls -lh /var/lib/nagios4/status.dat

# 4. Run custom plugins as the nagios user
sudo -u nagios /usr/lib/nagios/plugins/check_docker.sh openshelf-frontend
sudo -u nagios /usr/lib/nagios/plugins/check_docker.sh openshelf-backend
sudo -u nagios /usr/lib/nagios/plugins/check_mem.sh -w 80 -c 90
sudo -u nagios /usr/lib/nagios/plugins/check_service.sh docker
```

### Common Issues
- **`Error: Could not read host and service status information!`**: `nagios4.service` is stopped or failed validation so `/var/lib/nagios4/status.dat` is missing. Run `sudo nagios4 -v /etc/nagios4/nagios.cfg` and `sudo systemctl enable --now nagios4`.
- **Dashboard timeout on `:8080`**: Your public IP changed; update `my_public_ip` in `devops/terraform/terraform.tfvars` and run `terraform apply`.
- **HTTP `403 Forbidden` on `:8080/nagios4/`**: Check `/etc/apache2/conf-enabled/nagios4-cgi.conf` on EC2; if `Require ip` lists an older operator IP, update it to your current public IP and run `sudo systemctl reload apache2`.

---

## Related Documentation

- [System Architecture](./system-architecture.md)
- [DevOps Workflow](./devops-workflow.md)
- [Terraform Workflow](./terraform-workflow.md)
- [Ansible Workflow](./ansible-workflow.md)
