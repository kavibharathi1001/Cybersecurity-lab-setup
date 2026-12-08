<div align="center">

# 🛡️ Cybersecurity & Pentesting Lab Setup
### Networkwalks Academy — Cybersecurity Professional Program

**Week 01 — Building an Isolated Virtual Lab for Penetration Testing & Ethical Hacking**

[![Week](https://img.shields.io/badge/Week-01-8E2DB0?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-2AACC4?style=flat-square)](#)
[![Tools](https://img.shields.io/badge/Tools-VirtualBox%20%7C%20Kali%20Linux-2B1750?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

This repository documents **Week 01** of my Cybersecurity Professional internship at **Networkwalks Academy**. The goal of this week's project was to design and build an **isolated virtual penetration-testing lab** using **Oracle VirtualBox** and **Kali Linux** — the foundation environment every future offensive-security exercise in this program runs on.

The work covered installing the hypervisor, provisioning a Kali Linux guest, configuring an isolated lab network, verifying connectivity with real reconnaissance tooling, and capturing a baseline snapshot once everything was confirmed working.

📄 Full write-up: [`report/Week01_Cybersecurity_Report.pdf`](report/Week01_Cybersecurity_Report.pdf)

---

## 🎯 Learning Objectives

- Understand why isolated virtual labs are standard practice for safe penetration-testing and ethical-hacking work.
- Install and configure **Oracle VirtualBox** as a Type-2 hypervisor.
- Provision a **Kali Linux** VM with correct hardware allocation (CPU, RAM, disk) for a pentesting workload.
- Understand VirtualBox networking fundamentals and manual IPv4/DNS configuration.
- Verify lab connectivity using `ifconfig` and `ping`.
- Use **VirtualBox snapshots** to preserve a known-good environment state.
- Begin building professional technical documentation for cybersecurity project work.

---

## 🧰 Tools & Technologies

| Category | Tool |
|---|---|
| Hypervisor | Oracle VirtualBox 6.1.22 |
| Guest OS | Kali Linux 2025.2 (Debian-based) |
| Networking | Manual IPv4 configuration, Google Public DNS (8.8.8.8) |
| Verification | `ifconfig`, `ping` |
| Host OS | Windows |

---

## 📁 Repository Structure

```
networkwalks-B082-week1-Cybersecurity-lab-setup/
├── README.md                     
├── LICENSE
├── .gitignore
├── report/
│   └── Week01_Cybersecurity_Report.pdf   # Full report with every screenshot & explanation
└── screenshots/
    ├── 01-virtualbox-download.png
    ├── 02-virtualbox-install-complete.png
    ├── 03-kali-download.png
    ├── 04-vm-creation.png
    ├── 05-hardware-allocation.png
    ├── 06-vm-config-review.png
    ├── 07-kali-desktop.png
    ├── 08-ipv4-dns-config.png
    ├── 09-browser-homepage.png
    ├── 10-google-connectivity-check.png
    ├── 11-baseline-snapshot.png
    ├── 12-ifconfig-output.png
    └── 13-ping-verification.png
```

---

## 🖥️ Lab Setup Walkthrough

### 1. Installing Oracle VirtualBox
Downloaded and installed **VirtualBox 6.1.22** on the host machine as the Type-2 hypervisor for the lab.

<p align="center">
<img src="screenshots/01-virtualbox-download.png" width="650" alt="VirtualBox download page">
<br><sub>The official VirtualBox download page.</sub>
</p>

<p align="center">
<img src="screenshots/02-virtualbox-install-complete.png" width="420" alt="VirtualBox install complete">
<br><sub>Installation completed successfully.</sub>
</p>

### 2. Installing Kali Linux
Created a new VM named `kalilinux`, pointed at the Kali 2025.2 installer ISO, and allocated:
- **2048 MB** base memory *(initial create dialog requested 4096 MB; final VM settings show 2048 MB)*
- **1** virtual CPU
- **25 GB** virtual disk

VirtualBox's unattended-installation feature wasn't available for the Kali ISO (detected as an Ubuntu-based image), so the OS was installed manually.

<p align="center">
<img src="screenshots/03-kali-download.png" width="650" alt="Kali Linux download page">
<br><sub>The official Kali Linux download page — choosing the Virtual Machines image.</sub>
</p>

<p align="center">
<img src="screenshots/04-vm-creation.png" width="500" alt="VM creation dialog">
<br><sub>Creating the kalilinux VM and attaching the installer ISO.</sub>
</p>

<p align="center">
<img src="screenshots/05-hardware-allocation.png" width="650" alt="Hardware allocation">
<br><sub>Reviewing CPU allocation during setup.</sub>
</p>

<p align="center">
<img src="screenshots/06-vm-config-review.png" width="700" alt="VM configuration review">
<br><sub>Final VM configuration — 2048 MB RAM, Nested Paging + KVM Paravirtualization, 25 GB disk.</sub>
</p>

<p align="center">
<img src="screenshots/07-kali-desktop.png" width="650" alt="Kali Linux desktop">
<br><sub>Kali Linux desktop after a successful first boot.</sub>
</p>

### 3. Configuring the Network
Set the guest's IPv4 configuration manually — static address **10.0.0.2/24**, gateway **10.0.0.1** — with **8.8.8.8** (Google Public DNS) added for reliable name resolution independent of the host network.

<p align="center">
<img src="screenshots/08-ipv4-dns-config.png" width="550" alt="IPv4 and DNS configuration">
<br><sub>Manual IPv4 addressing with DNS server 8.8.8.8 configured.</sub>
</p>

Verified outbound connectivity by loading the local Kali homepage and then a live public site:

<p align="center">
<img src="screenshots/09-browser-homepage.png" width="550" alt="Kali browser homepage">
<img src="screenshots/10-google-connectivity-check.png" width="550" alt="Google connectivity check">
<br><sub>Confirming the browser loads local and public content successfully.</sub>
</p>

### 4. Creating a Baseline Snapshot
Once the lab was fully verified and working, a snapshot was captured to preserve this known-good state — allowing safe, instant reverts before/after future pentesting exercises.

<p align="center">
<img src="screenshots/11-baseline-snapshot.png" width="700" alt="Baseline snapshot">
<br><sub>Snapshot taken with the note: <i>"i have setup the ip configuration according to lab setup guide"</i>.</sub>
</p>

### 5. Verifying the Network Fix
Interface and connectivity were confirmed directly from the guest shell:

<p align="center">
<img src="screenshots/12-ifconfig-output.png" width="550" alt="ifconfig output">
<img src="screenshots/13-ping-verification.png" width="550" alt="Ping verification">
<br><sub>eth0 bound to 10.0.0.2/24, followed by a clean ping to 8.8.8.8 — 0% packet loss.</sub>
</p>

---

## 📚 Key Lessons Learned

- A virtual network adapter can be correctly configured on paper (IP, netmask, gateway, DNS) but still needs the interface actually brought **up** at the OS level (`ifconfig eth0 up`) before traffic flows.
- Manual IPv4 configuration plus an independent public DNS server (8.8.8.8) keeps the lab's name resolution reliable regardless of what the host network provides.
- Snapshotting **after** verifying the environment works — not immediately after install — ensures the preserved baseline is an actually-working state to revert to.
- Manual Kali installation (rather than relying on VirtualBox's unattended-install) builds a clearer mental model of what the installer is actually doing.
- Systematic verification (interface state → ping → browser check) catches issues a single "does the page load" check would miss.

---


## 👤 Author

**Kavibharathi**
Cybersecurity Professional Program
Networkwalks Academy

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](#)
[![GitHub](https://img.shields.io/badge/GitHub-kavibharathi1001-181717?style=flat-square&logo=github)](https://github.com/kavibharathi1001)

---

## 📄 License

This project's documentation is shared under the [MIT License](LICENSE). Tool names, logos, and third-party software (VirtualBox, Kali Linux) belong to their respective owners.

---

<div align="center">
<sub>Built as part of the Cybersecurity Professional Program at Networkwalks Academy.</sub>
</div>
