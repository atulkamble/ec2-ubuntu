# Amazon Linux 2023 EC2 with a graphical desktop

Install **GNOME** on Amazon Linux 2023 and use **Amazon DCV** to open the desktop in Chrome or Safari on your Mac. The steps below use an SSH tunnel, so the EC2 security group only needs inbound SSH. [AWS re:Post](https://repost.aws/articles/ARq0LbVvRwTRukVpS6Zt1uZw?utm_source=chatgpt.com)

## 1. Launch the EC2 instance

| Setting | Suggested value for the lab |
|---|---|
| AMI | Amazon Linux 2023, 64-bit x86 |
| Instance type | `t3.medium` |
| Storage | 30 GiB `gp3` |
| Public IPv4 | Enable |
| Key pair | Create or select a `.pem` key |
| Security group | SSH (`TCP 22`) from **My IP** |

From your Mac terminal, replace `EC2_PUBLIC_IP` and the key filename with your values:

```bash
chmod 400 ~/Downloads/my-key.pem
ssh -i ~/Downloads/my-key.pem ec2-user@EC2_PUBLIC_IP
```

## 2. Install GNOME and Amazon DCV

Run these commands **on EC2**. The `Desktop` package group installs GNOME and its login manager. The DCV web viewer enables browser access. [Administrator Guide](https://docs.aws.amazon.com/pdfs/dcv/latest/adminguide/dcv-ag.pdf?utm_source=chatgpt.com)

```bash
sudo dnf group install -y "Desktop"
sudo sed -i '/^\[daemon\]/a WaylandEnable=false' /etc/gdm/custom.conf
sudo systemctl set-default graphical.target
```

```bash
cd "$(mktemp -d)"
sudo rpm --import https://d1uj6qtbmh3dt5.cloudfront.net/NICE-GPG-KEY

curl -fLO "https://d1uj6qtbmh3dt5.cloudfront.net/nice-dcv-amzn2023-$(arch).tgz"
tar -xzf "nice-dcv-amzn2023-$(arch).tgz"
cd nice-dcv-*-amzn2023-"$(arch)"

sudo dnf install -y \
  ./nice-dcv-server-*.rpm \
  ./nice-dcv-web-viewer-*.rpm \
  ./nice-xdcv-*.rpm

sudo update-alternatives --install /usr/bin/X xdcv /usr/bin/Xdcv-console 11
sudo update-alternatives --set X /usr/bin/Xdcv-console
```

## 3. Configure the desktop session

Open the DCV config with `sudo nano /etc/dcv/dcv.conf`. Under the **existing** section headers, uncomment or update these settings so DCV creates the desktop session for `ec2-user` at startup. [AWS re:Post](https://www.repost.aws/articles/ARq0LbVvRwTRukVpS6Zt1uZw/install-gui-graphical-desktop-on-amazon-ec2-instances-running-amazon-linux-2023-al2023?utm_source=chatgpt.com)

```ini
[session-management]
create-session=true

[session-management/automatic-console-session]
owner="ec2-user"
```

Set the password you’ll use on the DCV login screen, then reboot:

```bash
sudo passwd ec2-user
sudo systemctl enable dcvserver
sudo reboot
```

After SSH reconnects, verify the session:

```bash
sudo dcv list-sessions
```

You should see `console` with `owner:ec2-user`.

## 4. Open the desktop from your Mac

Start the tunnel in a Mac terminal and leave it running:

```bash
ssh -i ~/Downloads/my-key.pem -N \
  -L 127.0.0.1:8443:127.0.0.1:8443 \
  ec2-user@EC2_PUBLIC_IP
```

Open **[https://localhost:8443](https://localhost:8443)** and sign in as **`ec2-user`** with the password you set. A certificate warning can appear on a fresh DCV installation using its default self-signed certificate. Keep port `8443` closed in the EC2 security group when using this tunnel. [AWS re:Post](https://repost.aws/articles/ARq0LbVvRwTRukVpS6Zt1uZw?utm_source=chatgpt.com)

If the browser connects but no desktop appears, check the service and session from EC2 with `sudo systemctl status dcvserver` and `sudo dcv list-sessions`.
