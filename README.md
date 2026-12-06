# realrate-infrastructure
Infrastructure as Code and deployment configuration for the Real Rate project (AWS, Terraform, Docker, CI/CD)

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