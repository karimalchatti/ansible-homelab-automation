# Ansible Homelab Automation

Idempotent Infrastructure-as-Code (`Ansible`) playbooks for zero-touch provisioning, security hardening, and bare-metal disaster recovery of headless Debian/Ubuntu servers.

## Repository Layout
* `ansible.cfg` — Default `Ansible` control configuration (`SSH` key auth, clean output).
* `inventory/hosts.ini` — Target host inventory template (`<SERVER_IP>` placeholder).
* `playbooks/baseline.yml` — Idempotent playbook installing core packages (`podman`, `ufw`, `git`, `curl`), locking down `sshd`, and enabling default-deny `UFW` rules.

## Disaster Recovery & Hardware Migration Workflow
This playbook enables full bare-metal node recovery or hardware migration (e.g., migrating workloads from a resource-constrained `3.7 GiB RAM / 11 GB` Acer Chromebook node to a `16 GB RAM / 256 GB NVMe` ThinkPad `Ubuntu Server` host) in two commands:
1. Verify connectivity: `ansible all -m ping`
2. Apply baseline state: `ansible-playbook playbooks/baseline.yml`

## Zero-Touch Node Migration & Disaster Recovery (`playbooks/migrate_node.yml`)

Rebuilds the complete hardened Linux + Kubernetes (`k3s`) + Helm v3 workload stack from scratch onto any blank Ubuntu/Debian x86_64 server (e.g., migrating from an Acer Chromebook node to a Lenovo ThinkPad or cloud stand-in) in under 3 minutes:

1. **OS Hardening & Firewall (`playbooks/baseline.yml`):** Installs baseline packages (`curl`, `git`, `ufw`, `podman`, `python3`, `htop`), enforces key-only SSH (`PermitRootLogin no`, `PasswordAuthentication no`), and enables default-deny `UFW`.
2. **Cluster & GitOps Restore (`playbooks/migrate_node.yml`):** Opens Kubernetes ports, installs `k3s` and `Helm v3`, clones `karimalchatti/k3s-helm-gitops-capstone`, and executes `helm upgrade --install capstone-web helm/cato-chart --wait`.

### Run Disaster-Recovery Migration Against a Fresh Host

    ansible-playbook -i inventory/hosts.ini playbooks/migrate_node.yml
