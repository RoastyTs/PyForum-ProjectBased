# Weekly DevOps Report — PyForum

**Date:** 17.12.2026  
**Project:** [PyForum](https://github.com/DevOps-ProjectLevel/pyforum)  
**Reporting period:** 10–17 December 2026  
**Focus:** Phase 2 — Infrastructure & Ansible

## 1. Summary

This week, I moved PyForum from a manually configured local environment to an automated, multi-server infrastructure. The original AlmaLinux VM was retained as a reference environment, while two new managed nodes were provisioned through a dedicated Ansible controller.

The main objective was achieved: the application is accessible through Nginx, runs through Gunicorn as a systemd service, and connects to PostgreSQL on a separate VM. The deployment is defined in reusable Ansible roles.

## 2. Completed Work

### 2.1. Production-like reference environment

- Deployed Python/Django with its dependencies in an isolated virtual environment.
- Initialized PostgreSQL and restored the project's existing SQL dump (`forum_d.sql`).
- Replaced Django's development server with Gunicorn and configured a systemd service.
- Configured Nginx as a reverse proxy and moved Gunicorn behind a loopback-only listener.
- Configured SCRAM-SHA-256 database authentication and firewalld.
- Investigated SELinux restrictions without permanently disabling enforcement.
- Disabled Django debug mode and replaced the wildcard host configuration with explicit allowed hosts.

The manual installation provided the reference procedure for implementing Ansible automation.

### 2.2. Multi-server infrastructure

Created three AlmaLinux 10 VMs in VirtualBox and configured a shared NAT Network (`10.0.2.0/24`), with DHCP disabled and static IPv4 addresses, gateway and DNS configured manually.

| Host | Private IP | Purpose |
| --- | --- | --- |
| ansible-controller | 10.0.2.10 | Infrastructure management and deployment |
| app-01 | 10.0.2.20 | Nginx, Gunicorn and Django |
| db-01 | 10.0.2.30 | PostgreSQL |

```text
Windows host
  ├── 127.0.0.1:2222 → ansible-controller:22
  │                         ├── SSH → app-01
  │                         └── SSH → db-01
  │
  └── 127.0.0.1:8080 → app-01:80 (Nginx)
                            │
                            ├── 127.0.0.1:8000 (Gunicorn/Django)
                            │
                            └── TCP 5432 → db-01 (PostgreSQL)
```

Established SSH key authentication with a dedicated `ansible` account and configured sudo privilege escalation. Verified inventory resolution, Ansible module execution, remote access, routing, SELinux and firewalld status before deployment.

### 2.3. Ansible project

Installed Ansible Core on the controller and organized provisioning logic into roles rather than a single monolithic playbook.

```text
ansible/
├── inventory/hosts.ini
├── group_vars/
│   ├── all.yml
│   ├── app.yml
│   ├── db.yml
│   └── vault.yml
├── roles/
│   ├── common/
│   ├── firewall/
│   ├── postgresql/
│   ├── app/
│   └── nginx/
├── db.yml
├── app.yml
└── site.yml
```

| Role | Implemented tasks |
| --- | --- |
| `common` | System package updates, baseline tools, firewalld installation and startup |
| `firewall` | SSH access, HTTP on APP only, PostgreSQL access from APP IP only |
| `postgresql` | Package installation, cluster initialization, network binding, SCRAM authentication, database and role creation, dump restore and object privileges |
| `app` | Git checkout, Python build/runtime dependencies, dedicated service account, venv, requirements, log directory, environment configuration, Django checks, static collection and Gunicorn |
| `nginx` | Reverse proxy, media alias, SELinux network permission, configuration validation and service management |

Implemented Jinja2 templates for the application environment, Gunicorn systemd unit and Nginx server block. Handlers are used to restart services when relevant tasks change their configuration.

The entry point, `site.yml`, prepares the application source first, provisions the database second, and configures the application last.

### 2.4. Database initialization and application deployment

The original SQL dump is part of the PyForum repository. Instead of cloning the entire repository onto DB-01, the playbook transfers only the SQL file:

```text
GitHub → APP-01 → Ansible Controller → DB-01
                    fetch             copy
```

The restore task uses a single PostgreSQL transaction and stops on SQL errors. A query checks for the existing `django_migrations` table before importing the dump, reducing the risk of recreating data during subsequent runs.

The application uses its own database role, `pyforum_user`, with CRUD privileges on existing tables and usage/read privileges on sequences, rather than connecting as the PostgreSQL superuser.

On APP-01, PyForum is deployed under `/opt/pyforum`. Gunicorn runs as the dedicated, non-login `pyforum` Linux user with three worker processes. Static assets are collected into a separate `staticfiles` directory, and Django and database connectivity checks are included in the role.

### 2.5. Security measures

- Used Ansible Vault for the database password and Django secret key; no secret values are included in this report.
- Generated the application `.env` from a template with restricted permissions (`0640`).
- Disabled debug mode and restricted Django's allowed hosts.
- Kept the application process separate from administrative and automation accounts.
- Restricted PostgreSQL network access to the application server in both firewalld and `pg_hba.conf`.
- Bound Gunicorn to localhost and published only the required HTTP and controller SSH ports on the Windows loopback interface.
- Configured SELinux's `httpd_can_network_connect` boolean to allow the Nginx-to-Gunicorn connection.

The automation account currently uses passwordless sudo and therefore has root-equivalent access on managed nodes. Its private SSH key must remain protected. Further SSH hardening and credential management are planned.

## 3. Issues Encountered and Resolutions

| Issue | Root cause / investigation | Resolution |
| --- | --- | --- |
| Python dependency installation failed: `pg_config executable not found` | The pinned `psycopg2` package required compilation and system development libraries. | Added `gcc`, `python3-devel` and `libpq-devel` to the application dependencies. |
| Django failed during initialization | The configured `logs/django.log` path did not exist. | Added creation of the log directory before Django startup. |
| PostgreSQL login failed with Ident authentication | The application's TCP connection was subject to the OS-identity authentication rule rather than password authentication. | Configured SCRAM-SHA-256 authentication and matching database credentials. |
| Nginx returned 502 Bad Gateway | SELinux blocked the reverse proxy connection to the working Gunicorn upstream. | Enabled the required SELinux network boolean; retained SELinux protection. |
| Gunicorn systemd startup failed with `203/EXEC` | Execution of the virtual environment entry point under the reference VM's home directory was denied. | Used a shell-based workaround on the reference VM; deployed the automated application under `/opt/pyforum` rather than under a personal home directory. |
| DNF update failed during package signature validation | A package could not be opened/validated. A corrupt or incomplete cached download was suspected. | Cleaned the DNF cache and retried without bypassing GPG verification. |
| SQL restore task failed during the initial Ansible run | Incorrect command/path spelling in the restore task. | Corrected the command to `psql` and the dump path to `/var/lib/pgsql/forum_d.sql`, then reran the deployment. |
| Ansible pip task failed: `No module named 'packaging'` | The managed node's system Python lacked a dependency required by the Ansible pip module. | Added `python3-packaging` to the application role, preserving reproducibility. |
| Reference VM returned HTTP 500 | The new database role lacked permissions on tables restored as `postgres`; Django logged an insufficient privilege error for `profiles_savedcompany`. | Granted required table and sequence privileges. Equivalent grants are included in the automated database role. |
| Images returned HTTP 404 | Media requests were forwarded to Django after disabling DEBUG. The same issue was reproduced on the reference VM. | Added a dedicated `/media/` alias in the Nginx template. Remaining logo paths and file access require final validation. |

## 4. Deployment Result

The automated infrastructure was deployed and the PyForum homepage was opened successfully at `http://localhost:8080`. The page displayed database-backed content and its basic navigation responded. The deployment no longer requires manually starting Django in a terminal.

The corrected Ansible project includes the fixes discovered during the deployment. The main Phase 2 objective — automated multi-server provisioning — has been reached.

**Pending validation:** full administrator login on the restored database, all media assets, a clean no-change rerun and a full reboot test. SMTP has not been connected to a real mail service; the current configuration uses Django's console email backend.

## 5. Next Steps — Phase 3: Docker & Docker Compose

- Build a PyForum Docker image with the required Python dependencies, a non-root runtime user and Gunicorn as the application server.
- Define the application and Nginx containers in Docker Compose, including internal networking, environment configuration, persistent media storage and health checks. Keep PostgreSQL on the dedicated database server.
- Evaluate Redis integration according to the application's requirements.
- Validate image builds, container restarts, database connectivity and data persistence. Apply container security practices and document the deployment.

Before transitioning, finish the pending Phase 2 validation described above: administrator access, media delivery, repeated Ansible runs, reboot recovery and documentation.

**Overall status:** Phase 1 completed; Phase 2 core deployment completed, final validation and hardening in progress.
