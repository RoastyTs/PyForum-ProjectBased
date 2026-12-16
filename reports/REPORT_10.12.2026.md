# Weekly DevOps Report — PyForum

**Date:** 10.12.2026  
**Project:** [PyForum](https://github.com/DevOps-ProjectLevel/pyforum)  
**Reporting period:** 7–10 December 2026  
**Focus:** Phase 1 — Production-like Baseline (manual local deployment)

## 1. Summary

The main objective for this reporting period was to select a project, understand its deployment requirements, and run the application locally.

I selected PyForum because its Python/Django and PostgreSQL stack is relevant to a future project. Since the available installation documentation was incomplete, I investigated the source code and configuration files to identify the actual application dependencies and startup procedure.

PyForum was successfully deployed on a local AlmaLinux 10 virtual machine. The main page and administrator authentication were tested. I then started transforming the development deployment into a production-like setup using Gunicorn and Nginx.

## 2. Completed Work

### 2.1. Application discovery

Reviewed the project structure and identified the components necessary for deployment:

| File or directory | Purpose |
| --- | --- |
| `manage.py` | Django management commands |
| `forum-sandbox/settings.py` | Application, database, logging and security settings |
| `forum-sandbox/wsgi.py` | WSGI application entry point |
| `requirements.txt` | Python dependencies |
| `.env.example` | Environment configuration reference |
| `forum_d.sql` | Existing PostgreSQL schema and data |
| `templates/`, `static/`, `media/` | Page templates, static assets and media files |

Determined that the existing database dump contained both application data and Django migration history. Instead of building an empty database through new migrations, I decided to restore the existing database state.

### 2.2. Local environment preparation

- Created an AlmaLinux 10 Minimal VM in VirtualBox.
- Configured and investigated virtual networking, including NAT and bridged connectivity.
- Installed Git, Python, pip, PostgreSQL and Node.js tooling.
- Cloned the original PyForum repository into `/home/student/pyforum`.
- Created and activated an isolated Python virtual environment.
- Installed project dependencies from `requirements.txt`, including Django 4.2.3, psycopg2, Gunicorn and WhiteNoise.
- Installed additional system-level build dependencies required to compile Python packages.

### 2.3. PostgreSQL configuration

- Initialized the PostgreSQL database cluster and enabled its systemd service.
- Created the `forum` database.
- Restored the existing SQL dump using `psql`.
- Configured password-based authentication over localhost using SCRAM-SHA-256, while retaining local peer authentication for database administration.
- Created the application's `.env` file with the database connection parameters and Django secret key.
- Verified that Django could connect to the restored database and read its migration history.

The SQL dump already contained an administrator account. I reset its password using Django's built-in management command rather than attempting to recover the original password from its stored hash.

### 2.4. First application startup and validation

Created the missing log directory and started Django from the project's virtual environment using its development server.

```text
Browser → VirtualBox VM:8000 → Django → PostgreSQL
```

Validated the main page from the host computer and accessed the administrator panel. The application's email-dependent functions were not fully tested because no real SMTP service was configured.

This completed the primary local deployment objective.

### 2.5. Production-like deployment

After validating the development server, I began replacing it with a more production-oriented architecture:

```text
Browser
   │ HTTP :80
   ▼
Nginx
   │ 127.0.0.1:8000
   ▼
Gunicorn → Django
              │ localhost:5432
              ▼
          PostgreSQL
```

- Configured Gunicorn to load the project's WSGI application with the correct module name.
- Tested the application independently of Django's development server.
- Installed Nginx and configured a reverse proxy with forwarded HTTP headers.
- Restricted Gunicorn to the loopback interface and configured HTTP access through firewalld.
- Investigated the SELinux restriction affecting Nginx's connection to Gunicorn.
- Started work on a systemd unit for Gunicorn to support automatic startup and process recovery.

The initial systemd integration and final production-like validation required additional work beyond the local deployment milestone.

## 3. Issues Encountered and Resolutions

| Issue | Root cause / investigation | Resolution |
| --- | --- | --- |
| Git clone failed with an unsupported protocol | An unexpected character was inserted before the HTTPS URL. | Used the correct repository URL and cloned over HTTPS. |
| Slow Git downloads and pip connection timeouts | Connectivity from the VM was unreliable; the exact external network cause was not established. | Investigated VirtualBox network modes and routing, then retried the installation. |
| `psycopg2` installation failed with `pg_config executable not found` | The Python package required native compilation and PostgreSQL development headers. | Installed `gcc`, `python3-devel` and `libpq-devel`, then completed dependency installation. |
| Django startup failed with `FileNotFoundError` | The logging configuration expected `logs/django.log`, but the directory did not exist. | Created the missing `logs/` directory before starting Django. |
| PostgreSQL rejected the application connection | The default Ident authentication rule did not match the application's password-based TCP connection. | Configured SCRAM-SHA-256 for IPv4 and IPv6 localhost connections and verified the database password. |
| Application was not accessible from the host | The development server required an externally reachable listener and the appropriate firewall rule; VM routing also required investigation. | Bound the development server to the appropriate interface, configured firewalld and restored connectivity. |
| Administrator password was unknown | The imported database contained a password hash, not the original password. | Reset the existing administrator's password with Django's management utility. |
| Gunicorn worker failed to boot | The command referred to `forum_sandbox`, while the actual project module is `forum-sandbox`. | Corrected the WSGI module path and successfully tested Gunicorn. |
| Nginx configuration reported a server name conflict | The default server block and the application configuration used the same catch-all name. | Adjusted the server block configuration and tested it with `nginx -t`. |
| Nginx returned 502 Bad Gateway | SELinux blocked the connection from Nginx to Gunicorn. | Enabled the appropriate SELinux network permission rather than permanently disabling SELinux. |

## 4. Deployment Result

The manual installation objective was achieved: PyForum was running on a local VM, connected to PostgreSQL and accessible from the host browser. Administrator access was tested successfully during the development-server deployment.

The basic production-like architecture was also tested with Gunicorn and Nginx. The reference VM will be used to identify the correct package dependencies, configuration steps and service requirements for infrastructure automation.

**Limitations:** SMTP is not configured. Full application functionality, service recovery after reboot, and the final security configuration have not yet been verified.

## 5. Next Steps — Phase 2: Infrastructure & Ansible (10–17 December)

- Design a multi-server lab with an Ansible controller, a dedicated application server and a dedicated database server; retain the existing VM as a reference.
- Prepare the new VMs, configure static networking, SSH key authentication and administrative access.
- Automate the manual deployment using Ansible inventory, variables, reusable roles, templates, handlers and Vault for secrets. Include the remaining baseline configuration and role-specific security controls in the automated deployment.
- Deploy PyForum with PostgreSQL on the separate database server, verify application connectivity and test repeatability.

**Overall status:** Phase 1 local deployment objective completed. Remaining production-like validation will carry into Phase 2.
