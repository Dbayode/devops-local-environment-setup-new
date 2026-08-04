# devops-local-environment-setup-new
Professional DevOps workstation setup using Ubuntu, Docker, Kubernetes, Terraform, Ansible, AWS CLI, Azure CLI, and Git.


# DevOps Local Environment Setup

## Overview

This project involved building a professional local development environment for DevOps engineering. The objective was to create a reliable and reproducible workstation capable of supporting containerization, Kubernetes orchestration, Infrastructure as Code (IaC), cloud development, and automation tools.

---

## Operating System

Ubuntu 24.04 LTS

---

## Package Manager

APT

---

## Development Tools Installed

- Git
- Visual Studio Code
- Docker
- Docker Compose
- Minikube
- kubectl
- Helm
- Terraform
- Ansible
- AWS CLI
- Azure CLI
- Node.js
- npm
- jq

---

## Installation Process

The operating system was first updated using the APT package manager.

Git was installed and configured with user credentials before Visual Studio Code was installed as the primary development environment.

Docker Engine and Docker Compose were installed to provide containerization capabilities. Docker was configured to allow non-root users to execute Docker commands.

Minikube, kubectl, and Helm were installed to provide a complete local Kubernetes environment.

Terraform and Ansible were installed to enable Infrastructure as Code and automated configuration management.

AWS CLI and Azure CLI were installed for cloud administration.

Node.js and jq were installed to support scripting and JSON processing.

Finally, every installation was verified using version commands.

---

## Verification

The following commands were executed successfully.

```bash
git --version
docker --version
docker compose version
kubectl version --client
helm version
terraform version
ansible --version
aws --version
az version
node -v
npm -v
jq --version
```

The Minikube cluster was successfully started.

```bash
minikube start --driver=docker
```

The Kubernetes node was verified.

```bash
kubectl get nodes
```

---

## Challenges Encountered

### Docker Permission Denied

After installation, Docker commands required sudo.

Solution

```bash
sudo usermod -aG docker $USER
```

Logged out and logged back in.

---

### Minikube Failed to Start

Docker service was not running.

Solution

```bash
sudo systemctl start docker
```

Restarted Minikube.

```bash
minikube delete

minikube start --driver=docker
```

---

### Terraform Repository Error

The HashiCorp repository key was missing.

Solution

Re-imported the GPG key and updated the package list before reinstalling Terraform.

---

## Lessons Learned

This project provided practical experience in:

- Linux package management
- Docker installation and configuration
- Kubernetes local cluster deployment
- Infrastructure as Code tooling
- Cloud command-line interfaces
- Environment verification
- Troubleshooting installation issues

The completed workstation now provides a stable environment for future DevOps projects involving Docker, Kubernetes, CI/CD pipelines, Terraform, Ansible, and cloud-native application development.
