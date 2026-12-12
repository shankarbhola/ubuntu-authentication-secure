# Ubuntu SSH Two-Factor Authentication (2FA) Setup Guide

## Step 1: Install the PAM Module

```bash
sudo apt update
sudo apt install libpam-google-authenticator -y
```

---

## Step 2: Run the Setup for Your User

```bash
google-authenticator
```

It will ask you a series of questions:

**Q1:** *Do you want authentication tokens to be time-based?*
```
y
```
→ It will display a **QR code** in the terminal + a secret key.  
**Scan the QR code** with your authenticator app right now (Google Authenticator / Authy / Microsoft Authenticator / Bitwarden).

**Q2:** *Do you want to update your ~/.google_authenticator file?*
```
y
```

**Q3:** *Do you want to disallow multiple uses of the same token?*
```
y
```
(More secure — prevents replay attacks)

**Q4:** *Do you want to increase the time window?*
```
n
```
(Keep it strict — 30 second window is fine)

**Q5:** *Do you want to enable rate-limiting?*
```
y
```
(Blocks brute force — max 3 attempts per 30 sec)

---

## Step 3: Configure PAM for SSH

```bash
sudo nano /etc/pam.d/sshd
```

Add this line **at the top** of the file:
```
auth [success=1 default=ignore] pam_succeed_if.so user = shankarbhola
auth required pam_google_authenticator.so
```

Save and exit: `Ctrl+X` → `Y` → `Enter`

---

## Step 4: Configure the SSH Daemon

```bash
sudo nano /etc/ssh/sshd_config
```

Find and change/add these lines:
```
KbdInteractiveAuthentication yes
UsePAM yes
AuthenticationMethods keyboard-interactive
```

> If you also use **SSH keys**, use this instead to allow both:
> ```
> AuthenticationMethods publickey,keyboard-interactive
> ```

Save and exit: `Ctrl+X` → `Y` → `Enter`

---

## Step 5: Restart SSH Service

```bash
sudo systemctl restart sshd
```

---

## Step 6: Test It (Very Important!)

⚠️ **Do NOT close your current session yet!**

1. Open a **new terminal window**
2. SSH into your server again
3. Enter your **password** when asked
4. Then enter the **6-digit OTP** from your authenticator app
5. If it works ✅ — you're all set!
6. If it fails ❌ — fix it from your still-open original session

---

## Login Flow After Setup

```
SSH into server
       ↓
Enter Username
       ↓
Enter Password
       ↓
Enter OTP (6-digit code from app)
       ↓
Access Granted ✅
```

---

## Setting Up 2FA for Other Users

Switch to each user and run the setup individually:

```bash
su - username
google-authenticator
```

Each user gets their own QR code to scan in their authenticator app.

---

## Allow Users Without 2FA to Still Login (Optional)

If some users don't have 2FA configured and you don't want them blocked, edit PAM config:

```bash
sudo nano /etc/pam.d/sshd
```

Change:
```
auth required pam_google_authenticator.so
```
To:
```
auth required pam_google_authenticator.so nullok
```

Then restart SSH:
```bash
sudo systemctl restart sshd
```

---

## Quick Reference

| Task | Command |
|---|---|
| Install module | `sudo apt install libpam-google-authenticator -y` |
| Setup for current user | `google-authenticator` |
| Setup for another user | `su - username` then `google-authenticator` |
| Edit PAM config | `sudo nano /etc/pam.d/sshd` |
| Edit SSH config | `sudo nano /etc/ssh/sshd_config` |
| Restart SSH | `sudo systemctl restart sshd` |

---

> 💡 **Tip:** Save your emergency scratch codes in a password manager. Each code is one-time use only and acts as a backup if you lose access to your authenticator app.
