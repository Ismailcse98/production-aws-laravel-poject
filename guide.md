# DevOps Projects

A collection of real-world DevOps projects focused on deploying, automating, securing, and monitoring production-grade Laravel applications on AWS.

---

## Repository Structure

```text
devops-projects/
│
├── 01-laravel-production-deployment/
│   ├── README.md
│   ├── architecture/
│   ├── diagrams/
│   ├── scripts/
│   ├── nginx/
│   ├── php/
│   ├── mysql/
│   ├── redis/
│   ├── supervisor/
│   ├── ssl/
│   ├── screenshots/
│   └── docs/
│
├── 02-zero-downtime-deployment/
│   ├── 01-blue-green-deployment-concept.md
│   ├── 02-infrastructure-setup.md
│   ├── 03-blue-green-server-architecture.md
│   ├── 04-nginx-traffic-switching.md
│   ├── 05-blue-environment-setup.md
│   ├── 06-green-environment-setup.md
│   ├── 07-shared-database-strategy.md
│   ├── 08-database-migration-strategy.md
│   ├── 09-health-check-implementation.md
│   ├── 10-automatic-rollback.md
│   ├── 11-github-actions-blue-green-cicd.md
│   └── 12-production-deployment-flow.md
│
├── 03-docker-ci-cd-pipeline/
│   ├── README.md
│   ├── docker/
│   ├── docker-compose/
│   ├── github-actions/
│   ├── dockerhub/
│   ├── deployment/
│   ├── screenshots/
│   └── docs/
│
├── 04-infrastructure-as-code/
│   ├── README.md
│   ├── terraform/
│   ├── ansible/
│   ├── aws/
│   ├── diagrams/
│   ├── screenshots/
│   └── docs/
│
├── 05-kubernetes-production/
│   ├── README.md
│   ├── manifests/
│   ├── ingress/
│   ├── configmap/
│   ├── secret/
│   ├── hpa/
│   ├── monitoring/
│   ├── screenshots/
│   └── docs/
│
└── 06-monitoring-security/
    ├── README.md
    ├── prometheus/
    ├── grafana/
    ├── alertmanager/
    ├── node-exporter/
    ├── security/
    ├── fail2ban/
    ├── firewall/
    ├── screenshots/
    └── docs/
```

---

# Projects Overview

| Project | Description |
|----------|-------------|
| **01. Laravel Production Deployment** | Deploy a Laravel application on AWS EC2 using Nginx, PHP-FPM, MySQL, Redis, Supervisor, and Let's Encrypt SSL. |
| **02. Zero Downtime Deployment** | Production-ready deployment strategy using release management, atomic symlink switching, rollback, and GitHub Actions. |
| **03. Docker CI/CD Pipeline** | Dockerize Laravel application and automate build, test, and deployment using GitHub Actions and Docker Hub. |
| **04. Infrastructure as Code** | Provision AWS infrastructure using Terraform and configure servers automatically with Ansible. |
| **05. Kubernetes Production** | Deploy Laravel application to Kubernetes using Deployments, Services, Ingress, ConfigMaps, Secrets, and Horizontal Pod Autoscaler. |
| **06. Monitoring & Server Security** | Monitor servers with Prometheus & Grafana and secure production servers using UFW, Fail2Ban, SSH hardening, and security best practices. |

---

# Technologies

## Cloud

- AWS EC2
- VPC
- IAM
- Route 53
- Security Groups
- Elastic IP

## Operating System

- Ubuntu Server
- Linux Administration

## Web Server

- Nginx

## Backend

- PHP
- Laravel

## Database

- MySQL
- Redis

## Containers

- Docker
- Docker Compose

## Infrastructure as Code

- Terraform
- Ansible

## CI/CD

- GitHub Actions

## Container Orchestration

- Kubernetes

## Monitoring

- Prometheus
- Grafana
- Alertmanager
- Node Exporter

## Security

- UFW
- Fail2Ban
- SSH Hardening
- SSL (Let's Encrypt)

---

# Learning Goals

- Production Server Deployment
- Zero Downtime Deployment
- Infrastructure Automation
- Docker & Containers
- CI/CD Pipeline
- Kubernetes Deployment
- Monitoring & Alerting
- Linux Server Administration
- Production Security
- DevOps Best Practices

---

# Target Audience

- Laravel Developers
- DevOps Engineers
- Cloud Engineers
- System Administrators
- Students preparing for DevOps interviews
- Anyone interested in Production Infrastructure

---

> Every project includes architecture diagrams, step-by-step documentation, configuration files, deployment scripts, screenshots, and real-world production examples.