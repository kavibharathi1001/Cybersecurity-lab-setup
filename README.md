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

📄 **Full write-up:** [`Week01_Cybersecurity_Report.pdf`](Week01_Cybersecurity_Report.pdf)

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
Cybersecurity-lab-setup/
├── README.md
├── Nat Network trobleshooting.md
├── Week01_Cybersecurity_Report.pdf
├── Week01_Cybersecurity_Report.docx
└── Screenshots/
    ├── virtualbox001.png
    ├── Screenshot 2026-08-15 144033.png
    ├── Screenshot 2026-08-15 144542.png
    ├── Screenshot 2026-08-15 145407.png
    ├── Screenshot 2026-08-15 145825.png
    ├── Screenshot 2026-08-15 150736.png
    ├── kalilinux01.png
    ├── kalilinux1.png
    ├── kali006.png
    ├── kalinet001.png
    ├── kalinet02.png
    ├── kalinet0010.png
    ├── kalinat008.png
    ├── kalisnap007.png
    ├── kaliweb001.png
    ├── kaliweb002.png
    ├── kaliweb003.png
    ├── kaliweb004.png
    ├── kalihome.png
    ├── kaligoogle.png
    └── googleping.png
```

---

## 🖥️ Lab Setup Walkthrough

### 1. Installing Oracle VirtualBox

Downloaded and installed **VirtualBox 6.1.22** on the host machine as the Type-2 hypervisor for the lab.

<p align="center">
<img src="[Screenshots/virtualbox001.png](https://github.com/kavibharathi1001/Cybersecurity-lab-setup/blob/4b4dfd5ce52e209a9495bf4ae7250ae731807a8a/Screenshots/virtualbox001.png)" width="650" alt="VirtualBox installation">
<br><sub>Oracle VirtualBox installation.</sub>
</p>

### 2. Installing Kali Linux

Created a new VM named `kalilinux`, pointed it at the Kali 2025.2 installer ISO, and allocated:

- **2048 MB** base memory
- **1** virtual CPU
- **25 GB** virtual disk

The OS was installed manually.

<p align="center">
<img src="Screenshots/kalilinux01.png" width="650" alt="Kali Linux VM creation">
<br><sub>Kali Linux virtual machine setup.</sub>
</p>

<p align="center">
<img src="Screenshots/kalilinux1.png" width="650" alt="Kali Linux hardware allocation">
<br><sub>VM hardware allocation review.</sub>
</p>

<p align="center">
<img src="Screenshots/kali006.png" width="650" alt="Kali Linux VM configuration">
<br><sub>Kali Linux VM configuration.</sub>
</p>

### 3. Configuring the Network

Configured the Kali guest manually with a static address **10.0.0.2/24**, gateway **10.0.0.1**, and DNS server **8.8.8.8**.

<p align="center">
<img src="Screenshots/kalinet001.png" width="650" alt="Initial Kali network configuration">
<br><sub>Initial network configuration.</sub>
</p>

<p align="center">
<img src="Screenshots/kalinet02.png" width="650" alt="Kali network configuration">
<br><sub>Manual IPv4 and DNS configuration.</sub>
</p>

<p align="center">
<img src="Screenshots/kalinet0010.png" width="650" alt="Network troubleshooting verification">
<br><sub>Network troubleshooting and verification.</sub>
</p>

<p align="center">
<img src="Screenshots/kalinat008.png" width="650" alt="NAT network configuration">
<br><sub>NAT network configuration.</sub>
</p>

### 4. Verifying Browser Connectivity

Confirmed that the Kali browser could load both local and public web content.

<p align="center">
<img src="Screenshots/kaliweb001.png" width="550" alt="Kali browser verification 1">
<img src="Screenshots/kaliweb002.png" width="550" alt="Kali browser verification 2">
</p>

<p align="center">
<img src="Screenshots/kaliweb003.png" width="550" alt="Kali browser verification 3">
<img src="Screenshots/kaliweb004.png" width="550" alt="Kali browser verification 4">
</p>

<p align="center">
<img src="Screenshots/kalihome.png" width="650" alt="Kali local homepage">
<br><sub>Kali local browser homepage.</sub>
</p>

<p align="center">
<img src="Screenshots/kaligoogle.png" width="650" alt="Google connectivity from Kali">
<br><sub>Google connectivity check from Kali Linux.</sub>
</p>

### 5. Creating a Baseline Snapshot

Captured a VirtualBox snapshot after the lab was configured and verified to preserve a known-good environment state.

<p align="center">
<img src="Screenshots/kalisnap007.png" width="700" alt="VirtualBox baseline snapshot">
<br><sub>Baseline snapshot created after successful configuration.</sub>
</p>

### 6. Verifying Network Connectivity

Verified end-to-end connectivity directly from the Kali guest.

<p align="center">
<img src="Screenshots/googleping.png" width="650" alt="Ping 8.8.8.8 verification">
<br><sub>Ping verification to Google's public DNS server (8.8.8.8).</sub>
</p>

For additional NAT troubleshooting, see [`Nat Network trobleshooting.md`](Nat%20Network%20trobleshooting.md).

---

## 📚 Key Lessons Learned

- A virtual network adapter can be correctly configured in the guest, but its interface must be brought up at the OS level before traffic flows.
- Manual IPv4 configuration plus an independent public DNS server keeps lab name resolution reliable.
- Snapshotting **after** verification preserves an actually working environment.
- Manual Kali installation provides a clearer mental model of the installer process.
- Verifying interface state, ping, browser access, and DNS catches problems individual checks may miss.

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
