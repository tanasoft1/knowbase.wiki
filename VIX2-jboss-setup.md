# Blue/Green Deployment Setup Documentation

## Overview
This setup uses two JBoss EAP instances (A: Blue on port 8080, B: Green on port 8180) on server 192.168.2.150 for zero-downtime deployments. Nginx proxies traffic, switching between instances. Jenkins pipeline automates: deploy to inactive (B first), health check, switch traffic, deploy to other (A), switch back, stop inactive.

## Components
- **JBoss Instances**:
  - A (Blue): Path `/home/vix2/jboss-a`, Service `jboss-eap-a.service`, Port 8080. Primary/active.
  - B (Green): Path `/home/vix2/jboss-b`, Service `jboss-eap-b.service`, Port 8180. Standby.

- **Nginx**:
  - Config: `/etc/nginx/sites-available/vix_ear.conf`.
  - Switches traffic by commenting/uncommenting upstream servers (8080 vs 8180).

- **Scripts** (in `/home/vix2/`):
  - `nginx_switch_blue.sh`: Switch to A (uncomment 8080, comment 8180, reload Nginx).
  - `nginx_switch_green.sh`: Switch to B (uncomment 8180, comment 8080, reload Nginx).
  - `health_check.sh <port> <ip>`: POST to `http://<ip>:<port>/vix.web/app` with JSON; retries 35x every 15s for HTTP 200.
  - `cleaner.sh <path> <service>`: Stops service, cleans logs/deployments, restarts (not shown, but used in pipeline).
  - `final_health_check.sh`: Checks via Nginx (implementation not shown).
  - Others: `log_cleaner.sh`, etc., for maintenance.

- **Jenkins Pipeline** (`Jenkinsfile` in repo `git@github.com:TomJerry-6757/vix_ear.git`):
  - Tools: Maven 3.9.8, JDK 17.0.11.
  - Stages: Git checkout, Maven build (`mvn clean install -Dfinal.name=vix.ear -f prod-pom.xml`), Blue/Green Deployment.
  - Uses `sshpass` with password `sysadmin123` for SSH/SCP (insecure; consider key-based auth).

## Deployment Process
1. Build EAR file (`vix.ear`).
2. Ensure Nginx on A (Blue).
3. For B (Green):
   - Clean/restart B.
   - Copy EAR to B deployments.
   - Start B service.
   - Health check B.
   - Switch Nginx to B.
4. For A (Blue):
   - Clean/restart A.
   - Copy EAR to A deployments.
   - Start A service.
   - Health check A.
   - Switch Nginx back to A.
5. Final health check via Nginx.
6. Stop B.
7. Rollback: If fail, switch back to A.

## Maintenance
- Monitor: `systemctl status jboss-eap-a/b.service`.
- Manual switch: Run switch scripts with sudo.
- Update pipeline: Edit Jenkinsfile, commit to main.
- Security: Replace `sshpass` with SSH keys.
- Logs: JBoss in standalone/log; Nginx in /var/log/nginx.