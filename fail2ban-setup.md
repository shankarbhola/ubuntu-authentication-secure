# SSH Hardening Guide — Oracle Linux / Ubuntu Server

A step-by-step guide to secure a fresh Linux server from SSH brute-force attacks.

---

## 1. Check for Ongoing Attacks

```bash
# View last 200 failed login attempts
sudo lastb | head -n 200

# View last 10 successful logins
sudo last -n 10 -i

# Check who is currently logged in
who
who am i

# Confirm your own public IP
curl icanhazip.com
```

---

## 2. Install & Configure fail2ban

### Install

```bash
sudo apt update
sudo apt install fail2ban -y
```

### Configure

Replace the entire `jail.local` file with a clean minimal config:

```bash
sudo nano /etc/fail2ban/jail.local
```

Paste the following:

```ini
[DEFAULT]
bantime  = 43200
findtime = 600
maxretry = 10
ignoreip = 127.0.0.1/8 YOUR_IP_HERE

[sshd]
enabled  = true
port     = ssh
logpath  = %(sshd_log)s
backend  = %(sshd_backend)s
```

> **Replace `YOUR_IP_HERE`** with your own IP to avoid locking yourself out.
> You can find your IP with: `curl icanhazip.com`

### Start & Enable

```bash
sudo systemctl start fail2ban
sudo systemctl enable fail2ban
sudo systemctl status fail2ban
```

### Verify it's working

```bash
sudo fail2ban-client status sshd
```

---

## 3. fail2ban Settings Reference

| Setting | Value | Meaning |
|---------|-------|---------|
| `maxretry` | `10` | Ban after 10 failed attempts |
| `findtime` | `600` | Within a 10 minute window |
| `bantime` | `43200` | Ban for 12 hours |

### Common bantime values

| Duration | Seconds |
|----------|---------|
| 5 minutes | `300` |
| 30 minutes | `1800` |
| 1 hour | `3600` |
| 12 hours | `43200` |
| 1 day | `86400` |
| 1 week | `604800` |

---

## 4. Useful fail2ban Commands

```bash
# Check banned IPs
sudo fail2ban-client status sshd

# Manually unban an IP
sudo fail2ban-client set sshd unbanip 1.2.3.4

# Watch live bans
sudo tail -f /var/log/fail2ban.log

# Restart after config changes
sudo systemctl restart fail2ban
```

---

## 5. Additional SSH Hardening (Recommended)

### Disable password authentication (use SSH keys only)

```bash
sudo nano /etc/ssh/sshd_config
```

Set:
```
PasswordAuthentication no
PermitRootLogin prohibit-password
```

Then restart SSH:
```bash
sudo systemctl restart sshd
```

### Block known bad IP ranges with UFW

```bash
sudo ufw deny from 2.57.122.0/24
sudo ufw deny from 45.148.10.0/24
sudo ufw enable
sudo ufw status
```

### Restrict SSH to your IP only (most secure)

```bash
sudo ufw allow from YOUR_IP to any port 22
sudo ufw deny 22
```

---

## 6. Troubleshooting

### fail2ban fails to start

```bash
# Check exact error
sudo fail2ban-client -x start

# Check logs
sudo journalctl -u fail2ban -n 50
```

**Common cause:** duplicate settings in `jail.local` (e.g. `bantime` defined twice).
Fix: replace the entire file with the minimal config above.

### Locked yourself out?

If you accidentally ban your own IP, wait for `bantime` to expire, or access the server via cloud console (Oracle Cloud → Instance → Console Connection) and run:

```bash
sudo fail2ban-client set sshd unbanip YOUR_IP
```

---

## 7. Verify Everything is Working

```bash
# fail2ban running
sudo systemctl status fail2ban

# SSH jail active
sudo fail2ban-client status sshd

# No unexpected active sessions
who

# Recent successful logins (should only be yours)
sudo last -n 10 -i

# Recent failed attempts (should reduce over time)
sudo lastb | head -n 50
```

---

## Notes

- `lastb` = failed logins (reads `/var/log/btmp`)
- `last` = successful logins (reads `/var/log/wtmp`)
- `Connection timed out` on attacker's side = ban is working correctly
- `Connection refused` = port closed but server reachable (not banned)
