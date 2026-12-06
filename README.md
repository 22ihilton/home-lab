<!-- Draft. [Brackets] = fill in or confirm. Don't publish your real public IP, VPN keys/configs, or router details. Delete this comment before pushing. -->

# Virtualized Home Lab

My personal lab for practicing system administration and security on both Linux and Windows.

## Hardware and hypervisor

- Host: [CPU / RAM / storage, e.g. Ryzen 5, 32 GB RAM]
- Hypervisor: [VirtualBox / VMware / Proxmox]

## Virtual machines

| VM | OS | Purpose |
|---|---|---|
| [ubuntu-desktop] | Ubuntu | Daily Linux practice |
| [ubuntu-srv] | Ubuntu Server | VPN, firewall, PatchMon |
| [kali] | Kali Linux | Attack and testing tools |
| [dc01] | Windows Server | Active Directory ([see AD lab](https://github.com/22ihilton/active-directory-lab)) |

## Network diagram

```
             [ Home router ]
                    │
        ┌───────────┴───────────┐
   [ Host / hypervisor ]   [ VPN clients ]
        │  (internal network [10.0.0.0/24])
  ┌─────┼───────────┬─────────────┐
 Kali  Ubuntu   Ubuntu Server   Windows Server
                (VPN + firewall
                 + PatchMon)
```
_[Replace with your real layout. A draw.io/Excalidraw PNG looks great here.]_

## What I configured

- **Self-hosted VPN** on Ubuntu Server: [WireGuard / OpenVPN], so I can reach the lab remotely
- **Host firewall** with [ufw / iptables / nftables]: default deny inbound, only [VPN port] and [SSH from VPN] allowed
- **PatchMon** to track patch status across all hosts from one dashboard

Example firewall rules (sanitized):
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow [51820]/udp        # VPN
sudo ufw allow from [10.8.0.0/24] to any port 22 proto tcp   # SSH only over VPN
sudo ufw enable
```

## What I learned

- [e.g. Why "default deny" matters and how easy it is to lock yourself out of SSH]
- [e.g. Keeping a handful of VMs patched is already work; that's why orgs need patch tracking]
