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
