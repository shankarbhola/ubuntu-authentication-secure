# Lock down the server: SSH only over Tailscale

> Before you start, make sure you can open your cloud provider's **web/serial console**. If the firewall goes wrong, that's your way back in.

## Step 1: Install Tailscale on the server

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Open the link it prints and log in. Then get the server's Tailscale IP:

```bash
tailscale ip -4      # e.g. 100.x.y.z
```

Install Tailscale on your laptop or phone too, and log in with the **same account**.

**Important:** in the Tailscale admin console (login.tailscale.com → Machines → your server → ⋯), choose **Disable key expiry**. If you skip this, the server's key expires after about 180 days and you lose access.

Also turn on **2FA** for the account you use to sign in to Tailscale (Google, GitHub, etc.), because that account now controls who can reach your server.

## Step 2: Test SSH over Tailscale (don't skip this)

From your laptop, with Tailscale connected:

```bash
ssh youruser@100.x.y.z
```

It should still ask for your Google Authenticator code as it does now. **Don't go on until this works.**

## Step 3: Set up the firewall (UFW)

```bash
sudo apt install ufw -y

sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow in on tailscale0        # all traffic arriving over Tailscale (includes SSH)
sudo ufw allow 41641/udp               # optional: lets Tailscale connect directly instead of via relay

sudo ufw enable
sudo ufw status verbose
```

Port 22 now isn't open to the public, but SSH still works through `tailscale0`.

If you'd rather allow only SSH over Tailscale, use this in place of the broader `tailscale0` rule:

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
```

## Step 4: Close the cloud provider's firewall too

If your provider has a firewall or security group (AWS Security Group, GCP/Azure/Oracle firewall, DigitalOcean Cloud Firewall), set its inbound rules to:

| Protocol | Port  | Purpose                  |
|----------|-------|--------------------------|
| TCP      | 80    | HTTP                     |
| TCP      | 443   | HTTPS                    |
| UDP      | 41641 | Tailscale direct (optional) |

**Delete the port 22 rule** there as well.
