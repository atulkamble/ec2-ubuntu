For a full Linux desktop on EC2, use **Ubuntu 24.04 LTS + XFCE + xrdp**. From your Mac, connect using **Windows App** over an SSH tunnel. Canonical documents xrdp for Ubuntu 24.04 on EC2. This setup uses XFCE for a lightweight desktop. [Ubuntu on AWS documentation](https://ubuntu.com/aws/docs/aws-how-to/instances/launch-ubuntu-desktop/?utm_source=chatgpt.com)

### 1. Launch the EC2 instance

In **EC2 → Instances → Launch instances**, use these settings for a lab:

| Setting | Value |
|---|---|
| AMI | Ubuntu Server 24.04 LTS, x86_64 |
| Instance type | `t3.medium` |
| Storage | 30 GiB `gp3` |
| Public IPv4 | Enable |
| Key pair | Select or create a `.pem` key |
| Security group | Allow SSH (`TCP 22`) from **My IP** only |

Keep RDP port `3389` closed in the security group. The SSH tunnel carries the desktop connection.

### 2. Install the Linux desktop

From your Mac terminal, connect to EC2. Replace the key path and `EC2_PUBLIC_IP` with your values.

```bash
chmod 400 ~/Downloads/my-key.pem
ssh -i ~/Downloads/my-key.pem ubuntu@EC2_PUBLIC_IP
```

Run these commands on EC2 as `ubuntu`:

```bash
sudo apt update
sudo apt install -y xfce4 xrdp xorgxrdp

echo 'startxfce4' > ~/.xsession
sudo usermod -aG ssl-cert xrdp
sudo passwd ubuntu

sudo systemctl enable xrdp
sudo systemctl restart xrdp
```

`sudo passwd ubuntu` sets the password you’ll use on the desktop login screen.

### 3. Open the desktop from your Mac

In a new Mac terminal, start the tunnel and leave it running:

```bash
ssh -i ~/Downloads/my-key.pem -N \
  -L 127.0.0.1:13389:127.0.0.1:3389 ubuntu@EC2_PUBLIC_IP
```

Open **Windows App → Add PC**, enter **`127.0.0.1:13389`**, and connect. On the xrdp login screen, select **Xorg** and sign in as **`ubuntu`** with the password you set.

If your instance already runs **Amazon Linux 2023**, use **Amazon DCV** for the desktop. It also supports browser access. [Amazon DCV](https://docs.aws.amazon.com/dcv/latest/adminguide/servers.html?utm_source=chatgpt.com)
