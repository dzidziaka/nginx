# 🚀 Proxmox & Nginx Automation Suite

This repository provides a full-stack automation pipeline for provisioning Virtual Machines on **Proxmox**, configuring **Nginx** as a reverse proxy, generating **Self-Signed SSL Certificates**, and managing the entire lifecycle via **Gitea Actions**.

---

## 📖 Project Overview

The workflow follows this specific sequence:

1.  **Provision**: Create/Update VM on Proxmox node `pvefx`.
2.  **Resize**: Expand the VirtIO disk to 20GB (ZFS).
3.  **Initialize**: Wait for `cloud-init` to finish updates.
4.  **Secure**: Generate a self-signed SSL certificate.
5.  **Configure**: Deploy Nginx via the `geerlingguy` role.
6.  **Sync**: Fetch the public certificate and create a **Gitea Pull Request** for the repo.

---

## 🛠 Prerequisites

### Ansible Collections & Roles
Ensure your Gitea-runner or local environment has the following installed:

```bash
# Required Collections
ansible-galaxy collection install community.proxmox
ansible-galaxy collection install community.crypto
ansible-galaxy collection install ansible.utils

# Required Roles
ansible-galaxy install geerlingguy.nginx  

.
├── .gitea/
│   └── workflows/
│       └── action.yml        # Gitea Actions CI/CD pipeline logic
├── inventory/
│   └── hosts                 # Inventory defining pvefx, nginx, and other nodes
├── playbooks/
│   ├── main.yml              # Entry point: orchestrates the full setup loop
│   ├── system-setup.yml      # VM provisioning, disk resizing, and cloud-init
│   ├── nginx-setup.yml       # Nginx role deployment and SSL certificate generation
│   └── README.md             # Documentation specific to playbook logic
└── README.md                 # Main project documentation and usage guide  

## 🔐 Gitea Secrets Configuration

To run the automation pipeline, you must configure the following secrets in your Gitea repository. These allow the runner to authenticate with your Proxmox node, access the VMs via SSH, and communicate back to the Gitea API.


| Secret Name | Purpose | Notes |
| :--- | :--- | :--- |
| **`SSH_PRIVATE_KEY`** | SSH access to infrastructure. | The private key for the user (e.g., `piotr.bartosik`) allowed to manage the VMs. |
| **`API_TOKEN_SECRET`** | Proxmox API authentication. | The **Secret** part of the API token generated in Proxmox (`root@pam!ansible-token`). |
| **`GITEA_TOKEN`** | Gitea API & Git operations. | A Personal Access Token (PAT) with **Write** access to `Repository` and `Pull Requests`. |