# Ansible Infrastructure Automation

## Overview

This project automates the setup of:
- **Nginx** web server
- **MySQL** database with sample data
- **PostgreSQL** database with sample data
- **Docker Swarm** with test service

## Prerequisites

- Ansible installed on control machine
- Ubuntu target server with SSH access
- Private SSH key configured

## Quick Start

```bash
# Run individual playbooks
ansible-playbook playbooks/nginx.yml
ansible-playbook playbooks/mysql.yml
ansible-playbook playbooks/postgresql.yml
ansible-playbook playbooks/docker-swarm.yml
```

## Playbooks

### Nginx (`nginx.yml`)
Installs and configures Nginx with a custom landing page.

![Nginx Running](screenshots/nginx-1.png)
![Nginx Page](screenshots/nginx-2.png)

### MySQL (`mysql.yml`)
Sets up MySQL server, creates `testdb` database with `users` table and sample data.

![MySQL Running](screenshots/MYSQL_run.png)
![MySQL Data](screenshots/MYSQL_data.png)

### PostgreSQL (`postgresql.yml`)
Deploys PostgreSQL, creates `testdb` database with `products` table and sample data.

![PostgreSQL Running](screenshots/Postgress_run.png)
![PostgreSQL Data](screenshots/Postgress_data.png)

### Docker Swarm (`docker-swarm.yml`)
Installs Docker, initializes Swarm mode, and deploys a test Nginx service.

![Docker Swarm Running](screenshots/Docker_swarm_run.png)
![Docker Swarm Test](screenshots/Docker_swarm_test.png)

## Configuration

- **Inventory**: `inventory.ini` - defines target hosts
- **Ansible Config**: `ansible.cfg` - project settings
- **SSH Key**: `ansible_aadith.pem` - private key for authentication

## Log Rotation

Log rotation is the process of automatically:
- Archiving old log files
- Compressing them
- Deleting very old logs
- to prevent disks from filling up.

![Log Rotation](screenshots/Log_rotation.png)

---


