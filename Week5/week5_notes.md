# Week 5 – Boot Process & Service Management (Ubuntu Server)

## Part 1 – Exploring the Boot Process

| Command | Explanation |
|---|---|
| `systemctl get-default` | Shows the current default boot target (e.g. `multi-user.target` for CLI-only boot). |
| `systemctl list-units --type=target` | Lists all currently loaded boot targets (multi-user, graphical, rescue, etc.). |
| `sudo systemctl isolate rescue.target` | Switches the system into rescue (single-user/maintenance) mode. |
| `sudo systemctl isolate multi-user.target` | Returns the system to normal multi-user mode. |

## Part 2 – Service Management

| Command | Explanation |
|---|---|
| `systemctl list-units --type=service --state=running` | Lists all services currently active/running. |
| `systemctl status ssh` | Shows detailed status of the SSH service (active/inactive, recent log lines, PID). |
| `sudo systemctl start ssh` | Starts the SSH service. |
| `sudo systemctl stop ssh` | Stops the SSH service. |
| `sudo systemctl restart ssh` | Stops then starts the SSH service (used after config changes). |
| `sudo systemctl enable ssh` | Configures SSH to start automatically at boot. |
| `sudo systemctl disable ssh` | Prevents SSH from starting automatically at boot. |
| `systemctl is-enabled ssh` | Checks whether SSH is currently set to enabled or disabled at boot. |

## Part 3 – Troubleshooting Services

| Command | Explanation |
|---|---|
| `sudo systemctl stop ssh` | Simulates a failed/stopped service for troubleshooting practice. |
| `systemctl status ssh` | Confirms the service is inactive (dead). |
| `journalctl -u ssh --since "5 minutes ago"` | Views recent log entries for the SSH service to diagnose the failure. |
| `sudo systemctl start ssh` | Restarts the service to resolve the simulated issue. |

## Part 5 – Student Exercise (Apache always-on, vsftpd manual-only)

**Scenario:** Apache (`apache2`) must always run after boot; FTP (`vsftpd`) should be available but not start automatically.

| Command | Explanation |
|---|---|
| `sudo apt update` | Refreshes the package index before installing (needed to avoid stale-mirror 404 errors). |
| `sudo apt install apache2 vsftpd -y` | Installs the Apache web server and vsftpd FTP server. |
| `sudo systemctl enable apache2` | Ensures Apache starts automatically on every boot. |
| `sudo systemctl disable vsftpd` | Prevents vsftpd from starting automatically at boot (can still be started manually when needed). |
| `sudo reboot` | Reboots the VM to test that the enable/disable settings persist. |
| `systemctl is-enabled apache2` | Verifies Apache boot status — expected result: `enabled`. |
| `systemctl is-enabled vsftpd` | Verifies vsftpd boot status — expected result: `disabled`. |

## Issues Encountered & Fixes

- **404 errors on `apt install`** from a stale security mirror — resolved by running `sudo apt update` before retrying the install.
- **"Waiting for cache lock" / dpkg lock held by unattended-upgrades`** — the automatic background updater was holding the package lock. Resolved by stopping the service (`sudo systemctl stop unattended-upgrades`) and waiting for the lock to clear, then retrying the install.
- **dpkg "Daemons using outdated libraries" restart prompt** — a normal post-update prompt asking which services to restart; accepted the default selections and confirmed with `<Ok>`.

## Screenshots

### 1. `systemctl get-default` output
![systemctl get-default showing graphical.target](Screenshot%202026-09-14%20124411.png)

### 2. `systemctl list-units --type=target` output
![systemctl list-units --type=target](Screenshot%202026-09-14%20124430.png)

### 3. Switching to rescue mode (`systemctl isolate rescue.target`)
![sudo systemctl isolate rescue.target](Screenshot%202026-09-14%20124447.png)

### 4. Returning to multi-user mode + listing running services
![isolate multi-user.target and list running services](Screenshot%202026-09-14%20124550.png)

### 5. Installing OpenSSH server
![sudo apt install openssh-server -y](Screenshot%202026-09-14%20124615.png)

### 6. SSH service management (start / stop / restart / enable / disable / is-enabled)
![SSH start stop restart enable disable is-enabled](Screenshot%202026-09-14%20124636.png)

### 7. SSH stopped — `inactive (dead)` status + journalctl
![systemctl stop ssh, status inactive, journalctl](Screenshot%202026-09-14%20124753.png)

### 8. Restarting SSH + apt update / install (dpkg lock wait)
![start ssh, apt update, apt install apache2 vsftpd with lock wait](Screenshot%202026-09-14%20124816.png)

### 9. "Daemons using outdated libraries" restart prompt
![Package configuration - Daemons using outdated libraries](Screenshot%202026-09-14%20124849.png)

### 10. Enabling apache2 and disabling vsftpd
![sudo systemctl enable apache2 and disable vsftpd](Screenshot%202026-09-14%20124902.png)

### 11. Verifying boot status — apache2 `enabled`, vsftpd `disabled`
![systemctl is-enabled apache2 and vsftpd](Screenshot%202026-09-14%20124912.png)
