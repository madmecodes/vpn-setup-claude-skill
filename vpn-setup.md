# vpn-setup

Set up a personal OpenVPN server on any cloud VM for US (or any region) browsing. Tested on GCP us-central1 with macOS Tunnelblick client.

## Why OpenVPN over TCP 443

- WireGuard uses UDP — many ISPs (especially in India) silently drop UDP to foreign hosts. Always use OpenVPN TCP 443 for reliability.
- TCP 443 looks like HTTPS to ISPs and is never blocked.
- Tunnelblick is the best macOS client (free, open source).

## Server requirements

- Any Linux VM (Ubuntu 22.04/24.04 recommended)
- Public IP
- Firewall must allow TCP 443 inbound

## Step 1 — Open firewall for TCP 443

### GCP
```bash
gcloud compute firewall-rules create openvpn-tcp-443 \
  --allow tcp:443 \
  --source-ranges 0.0.0.0/0 \
  --project <PROJECT_ID>
```

### AWS
```bash
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp --port 443 \
  --cidr 0.0.0.0/0
```

### DigitalOcean
In the control panel: Networking → Firewalls → add inbound rule TCP 443 from any.
Or use `doctl`:
```bash
doctl compute firewall add-rules <firewall-id> \
  --inbound-rules "protocol:tcp,ports:443,address:0.0.0.0/0"
```

### Azure
```bash
az network nsg rule create \
  --resource-group <rg> --nsg-name <nsg> \
  --name openvpn --priority 100 \
  --protocol Tcp --destination-port-ranges 443 \
  --access Allow --direction Inbound
```

## Step 2 — SSH into the server

### GCP
```bash
gcloud compute ssh <instance-name> --zone=<zone>
```

### AWS / DigitalOcean / Azure / others
```bash
ssh ubuntu@<public-ip>   # or root@, ec2-user@, etc.
```

## Step 3 — Install OpenVPN

```bash
curl -O https://raw.githubusercontent.com/angristan/openvpn-install/master/openvpn-install.sh
chmod +x openvpn-install.sh

sudo bash openvpn-install.sh install \
  --endpoint <PUBLIC_IP> \
  --port 443 \
  --protocol tcp \
  --dns cloudflare \
  --no-client-ipv6
```

- Replace `<PUBLIC_IP>` with the server's public IP.
- Script installs OpenVPN, sets up PKI, enables IP forwarding, and configures iptables NAT automatically.

## Step 4 — Create a client config

```bash
sudo bash openvpn-install.sh client add mac --output /tmp/mac.ovpn
```

## Step 5 — Download the config to Mac

```bash
# GCP
gcloud compute scp <instance-name>:/tmp/mac.ovpn /tmp/mac.ovpn --zone=<zone>

# SSH-based (AWS, DO, Azure)
scp ubuntu@<public-ip>:/tmp/mac.ovpn /tmp/mac.ovpn
```

## Step 6 — Patch the client config (critical)

The default config causes a routing loop on macOS. Always add these lines after `verb 3`:

```
route-delay 2
route-nopull
route <PUBLIC_IP> 255.255.255.255 net_gateway
route 0.0.0.0 128.0.0.0
route 128.0.0.0 128.0.0.0
dhcp-option DNS 1.1.1.1
dhcp-option DNS 1.0.0.1
```

Replace `<PUBLIC_IP>` with the server's public IP.

Why each line:
- `route-nopull` — ignore server's pushed routes (avoids macOS conflicts)
- `route <PUBLIC_IP> 255.255.255.255 net_gateway` — keep server IP on physical gateway (prevents routing loop / "No route to host" disconnect)
- `route 0.0.0.0 128.0.0.0` + `route 128.0.0.0 128.0.0.0` — manually route all traffic through VPN (covers entire IPv4 space)
- DNS lines — use Cloudflare DNS through the tunnel

## Step 7 — Import into Tunnelblick

```bash
open /tmp/mac.ovpn
```

Tunnelblick will prompt to install. Choose "Only Me". Connect. When asked about nameservers, choose "Set nameservers (3.1+)".

## Step 8 — Verify

```bash
curl https://ifconfig.me
# should return the server's public IP
```

## Troubleshooting

### curl: (6) Could not resolve host
DNS is not going through the VPN. Check that `dhcp-option DNS` lines are in the config and Tunnelblick nameserver setting is "Set nameservers (3.1+)".

### read TCPv4_CLIENT: No route to host — connection resets after ~15s
Missing `route <SERVER_IP> 255.255.255.255 net_gateway`. The VPN routes are capturing traffic back to the server itself, creating a loop. Add that line.

### WireGuard shows Active but no handshake / no data received on server
UDP is blocked by your ISP. Switch to OpenVPN TCP 443. Do not bother debugging WireGuard on Indian ISPs.

### curl returns real IP even when connected
The `redirect-gateway` push from the server is not being applied by Tunnelblick. Use `route-nopull` + manual routes as described in Step 6.

## Network interface names by provider

Used in iptables PostUp rules if setting up manually:
- GCP: `ens4`
- AWS: `eth0` (older) or `ens5` (Nitro)
- DigitalOcean: `eth0`
- Azure: `eth0`
- Hetzner: `eth0`

The angristan script auto-detects this, so only relevant if configuring manually.

## Adding more clients

```bash
sudo bash openvpn-install.sh client add <name> --output /tmp/<name>.ovpn
```

Each client gets its own certificate. Share the patched .ovpn file.
