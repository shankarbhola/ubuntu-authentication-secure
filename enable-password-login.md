# Enable SSH Root Login with Password Authentication

## Step 1: Edit SSH Configuration
```bash
sudo nano /etc/ssh/sshd_config
```
## Step 2: Update Configuration
Add or modify the following lines:

```bash
PermitRootLogin yes
PasswordAuthentication yes
KbdInteractiveAuthentication yes
UsePAM yes
```

## Step 3: Set Root Password

```bash
sudo passwd root
```

## Step 4: Restart SSH Service
```bash
sudo systemctl restart ssh
```
## Step 5: Create user

```bash
sudo adduser shankarbhola
```

## Step 6: Give root (sudo) access
```bash
sudo usermod -aG sudo shankarbhola
```
