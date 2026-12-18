# Ansible Baseline

Baseline IaC structure for provisioning new hosts (`base_docker_nginx` role: Docker, Nginx reverse proxy, and template). Kept separate from the live `develop` deployment scripts.

## Structure

* `site.yml` – Entry playbook.
* `inventory/` – Example inventory files (`hosts.ini.example`); real hosts/IPs are not committed.
* `roles/base_docker_nginx/` – Tasks, handlers, and Nginx template (`realrate.conf.j2`).

## Syntax Check (WSL)

```bash
ansible-playbook -i ansible/inventory/hosts.ini.example ansible/site.yml --syntax-check
```

## Notes
Do not store secrets, real server IPs or local SSH key paths in this directory.
Intended as a starting baseline, not an active part of the current deployment pipeline.

