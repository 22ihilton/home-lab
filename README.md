# Virtualized Home Lab

My personal lab for practicing system administration and security on both Linux and Windows.

## Virtual machines

| VM | Purpose |
|---|---|
| Ubuntu | Everyday Linux practice |
| Ubuntu Server | Self-hosted VPN, firewall, and PatchMon |
| Kali Linux | Security testing tools |
| Windows Server 2025 | Active Directory domain controller ([see AD lab](https://github.com/22ihilton/active-directory-lab)) |

All of them run on a single hypervisor host.

## What I configured

- **Self-hosted VPN** on Ubuntu Server, so I can reach the lab remotely without exposing services directly to the internet
- **Firewall** on Ubuntu Server to control what traffic is allowed in and out
- **PatchMon** to track patch status across all hosts from one dashboard

## Firewall approach

The idea is **default deny**: block everything inbound, then allow only what's needed. Here's an example of that approach with `ufw`, shown as an illustration rather than my exact config:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow <vpn-port>/udp                                   # VPN only
sudo ufw allow from <vpn-subnet> to any port 22 proto tcp     # SSH only over the VPN
sudo ufw enable
```

## Takeaways

- Remote access through a VPN is much safer than opening management ports to the internet.
- Even a handful of machines drift out of date quickly, which is why organizations need patch tracking.
- Running Linux and Windows side by side builds the habits a SOC analyst needs to read logs from both.
