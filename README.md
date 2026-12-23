# Homelab Writeups

Hands-on IT projects from my personal homelab. Each writeup documents what I built, the tools I used, and the support tasks I practiced — Active Directory on KVM/QEMU, a Linux home network with NFS storage, firewall rules, snapshots, and self-hosted services.

**Christian Dias** · CompTIA A+ Certified · West Haven, CT

---

## 1. Virtualized Active Directory & IT Help Desk Lab

![Architecture diagram: Linux host running KVM/QEMU with a Windows Server 2022 Domain Controller and a Windows 11 client](project1-ad-lab.png)

**Goal:** Build a working Active Directory domain from scratch on virtual machines and practice real Tier 1 help desk tasks against it.

**What I built**
- Deployed two virtual machines on a Linux host with **KVM/QEMU + virt-manager**: a **Windows Server 2022** server and a **Windows 11** client, using `qcow2` virtual disks.
- Installed **Active Directory Domain Services (AD DS)** and **DNS**, then promoted the server to a **Domain Controller**.
- Created an **organizational unit (OU) structure**, user accounts, and security groups to model a small organization.
- Built and linked **Group Policy Objects (GPOs)** to the OUs to enforce settings on the client.
- Joined the Windows 11 client to the domain.

**Support scenarios practiced**
- Account lockouts and password resets (help desk tickets)
- Domain login and Group Policy application on the client
- Network connectivity and DNS resolution troubleshooting

**Tools:** Windows Server 2022 · Windows 11 · Active Directory Domain Services · DNS · Group Policy · KVM/QEMU · virt-manager · libvirt · Linux (Arch)

**Timeline:** September – October 2026

---

## 2. Linux Home Network & Cross-Platform NFS Storage

![Architecture diagram: dual-boot desktop workstations using NFS over a home LAN to a Linux storage server](project2-home-network.png)

**Goal:** Connect desktop machines to a Linux server over the local network so files and peripherals can be shared securely across platforms.

**What I built**
- Built and maintained a **multi-node home network**: desktop workstations (dual-booting Windows 11 and Linux) connecting to a **Linux storage and input server**.
- Exported a shared storage directory over **NFS** and mounted it at `/mnt` on the client machines.
- Secured the setup with **UFW firewall rules** on both ends — default-deny inbound, opening only the services needed on the LAN.
- Managed **dual-boot configurations** (Windows on NTFS alongside Linux on a **LUKS-encrypted Btrfs** root), storage partitioning, and **Btrfs snapshots** with Snapper and Timeshift for rollback.
- Set up shared keyboard and mouse control across machines (**input bridging**) so peripherals could be shared too.

**Sanitized configuration excerpt** — the NFS export from `/etc/exports`:

```
/media/storage  *(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)
```

**Tools:** Linux (Arch/Omarchy, Ubuntu, Mint) · NFS (`nfs-utils`) · UFW · Btrfs · Snapper · Timeshift · LUKS

**Timeline:** Ongoing homelab

---

## 3. Self-Hosted Media, Photo Backup & Remote Access

![Architecture diagram: Jellyfin, Immich, and Tailscale running on the Windows 11 side of a dual-boot PC, streaming from a living-room all-in-one and backing up two phones](project3-media-services.png)

**Goal:** Run practical self-hosted services on the Windows 11 side of the dual-boot PC — stream a home media library, back up family phones, and reach everything securely from outside the house.

**What I built**
- Installed **Jellyfin Media Server** on Windows 11 with the official Windows installer and pointed it at a library of TV shows, movies, podcasts, and audiobooks.
- The media lives on a **1 TB shared folder on a living-room all-in-one** connected by wired Ethernet. Windows maps that share as a regular drive letter with **`net use`**, and Jellyfin reads from the mapped drive.
- Self-hosted **Immich** to automatically back up photos and videos from two phones (mine and my fiancée's) instead of relying on a third-party cloud.
- Set up **Tailscale** (private mesh VPN) for encrypted remote access to the self-hosted services when away from home.

**Sanitized command used to map the share on Windows:**

```bat
net use J: \\<all-in-one-host>\<share-name> /persistent:yes
```

**Tools:** Windows 11 · Jellyfin · Immich · Tailscale · SMB file sharing (`net use`) · wired Ethernet home LAN

**Timeline:** December 2026

---

## Skills demonstrated

`Active Directory` · `Group Policy` · `Windows Server 2022` · `Windows 11` · `Virtualization` · `KVM/QEMU` · `Linux` · `NFS` · `SMB file sharing` · `TCP/IP & subnetting` · `DNS` · `DHCP` · `UFW firewall` · `Btrfs snapshots` · `LUKS encryption` · `Jellyfin` · `Immich` · `Tailscale VPN` · `Self-hosting` · `Hardware & PC assembly` · `Help desk troubleshooting`

---

*All projects are personal homelab work on my own hardware. Screenshots and diagrams are original; no client or employer systems are shown.*
