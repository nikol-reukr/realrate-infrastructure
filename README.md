# realrate-infrastructure
Infrastructure as Code and deployment configuration for the Real Rate project (AWS, Terraform, Docker, CI/CD)

## Repository Structure

* `environments/develop/` — Docker Compose configuration and environment template (`.env.example`) for the dev environment; live `.env` is kept untracked on the VM.
* `nginx/realrate.conf` — Nginx site configuration (HTTPS, frontend/static routing, API/admin proxy), synced to `/etc/nginx/sites-available/realrate`.
* `systemd/` — Host-level `systemd` units for scheduled maintenance tasks.
* `ansible/` – Baseline IaC structure (`site.yml`, `roles/base_docker_nginx/`, inventory examples) for provisioning new hosts.

## Architecture & CI/CD

* Current live baseline (`develop`): AWS EC2, Nginx reverse proxy and Docker Compose deployed via GitHub Actions (GitHub App auth).
* Infrastructure-as-Code (`ansible/`): Baseline for provisioning new nodes (roles, inventory examples, templates), kept separate from live deploy scripts so existing `develop` traffic isn't affected.

## Nginx & TLS (Certbot)
TLS certificates are issued and renewed on the VM via Certbot under /etc/letsencrypt/ and are not stored in Git.

To sync and apply the repository configuration on the VM:

```bash
sudo cp /home/ubuntu/realrate-infrastructure/nginx/realrate.conf /etc/nginx/sites-available/realrate
sudo ln -sfn /etc/nginx/sites-available/realrate /etc/nginx/sites-enabled/realrate
sudo nginx -t
sudo systemctl reload nginx
```

## Docker Compose

Start or update the stack from the target environment directory:

```bash
cd ~/realrate-infrastructure/environments/develop
docker compose up -d
```


## Scheduled Token Cleanup (`systemd`)

To prevent the database token table from growing indefinitely, expired authentication tokens are cleaned up automatically once a day using Django's `flushexpiredtokens` management command (active user sessions are unaffected).

### Files

* `systemd/flush-expired-tokens.service` — `oneshot` systemd unit that runs `python manage.py flushexpiredtokens` inside the `web` container via Docker Compose.
* `systemd/flush-expired-tokens.timer` — systemd timer that triggers the service daily at `03:00` (`Persistent=true` ensures missed runs execute after a server reboot).

### Installation & Setup

Copy the unit files to `/etc/systemd/system/`, reload the systemd daemon, and enable the timer:

```bash
sudo cp /home/ubuntu/realrate-infrastructure/systemd/flush-expired-tokens.service /etc/systemd/system/
sudo cp /home/ubuntu/realrate-infrastructure/systemd/flush-expired-tokens.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now flush-expired-tokens.timer