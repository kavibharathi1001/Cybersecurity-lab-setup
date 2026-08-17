# 🔧 Troubleshooting Case Study: VirtualBox NAT Network Connectivity Issue

**Project:** Cybersecurity & Pentesting Lab Setup — Week 01
**Environment:** Oracle VirtualBox + Kali Linux guest, Windows host

---

## Summary

While setting up the isolated Kali Linux lab, the guest machine could not obtain a working IP configuration through the VirtualBox **NAT Network**. This document walks through how the problem was diagnosed, fixed, and verified.

---

## 1. The Problem

VirtualBox's **NAT Network** is a shared virtual network object that lets multiple lab VMs reach the internet — and each other — through a single configurable network, rather than each VM using its own isolated NAT adapter.

In this case, the NAT Network object existed and was attached to the Kali guest, but the guest was not receiving a usable IP address. This is a known real-world VirtualBox quirk: **a NAT Network can exist and appear attached without its DHCP service actually being enabled**, leaving the guest without a working network configuration even though everything looks correctly set up in the GUI.

---

## 2. Diagnosis

Steps taken to isolate the cause:

1. Reviewed the guest's own IPv4 settings (GNOME Network Connections) — confirmed correct.
2. Since the guest-side configuration was fine, the investigation moved to the **host-side VirtualBox network configuration**.
3. Identified that the NAT Network's **DHCP server was not enabled**, meaning the guest had no way to receive an IP lease.

**Key takeaway:** when a guest can't get network settings, don't assume the fault is inside the guest OS — check whether the problem sits one layer down, in the hypervisor's own virtual networking configuration.

---

## 3. The Fix

Resolved from an elevated host terminal using **VBoxManage**, VirtualBox's command-line management tool:

```bash
# 1. Explicitly enable the NAT Network's built-in DHCP server
VBoxManage natnetwork modify --netname NatNetwork --dhcp on

# 2. Ensure the NAT Network object itself is enabled
VBoxManage natnetwork modify --netname NatNetwork --enable

# 3. Stop the network so the fix applies cleanly
VBoxManage natnetwork stop --netname NatNetwork

# 4. Restart the network with the corrected configuration
VBoxManage natnetwork start --netname NatNetwork
```



> Steps 3–4 matter: applying a DHCP config change to an already-running network doesn't reliably take effect until the network is restarted.

---

## 4. Verification

A short battery of checks was run from inside the Kali guest to confirm the fix worked end-to-end — each one isolating a different layer of the network stack:

```bash
# Local connectivity — can we reach the gateway?
ping -c 4 10.0.0.1

# Internet reachability — can we reach the outside world?
ping -c 4 8.8.8.8

# DNS resolution — does name resolution work end-to-end?
nslookup networkwalks.com

# Tooling check — is the lab's core reconnaissance tool functional?
nmap --version
```

### Result

| Check | Outcome |
|---|---|
| Gateway ping (`10.0.0.1`) | ✅ 0% packet loss |
| Public internet ping (`8.8.8.8`) | ✅ 0% packet loss |
| DNS resolution (`nslookup`) | ✅ Resolved correctly |
| Nmap tooling check | ✅ Operational |

The NAT Network connectivity issue was fully resolved, completing a working, verified, internet-connected lab environment ready for a baseline snapshot.

---

## 5. Why This Matters

This wasn't just a one-off fix — it reinforced a transferable troubleshooting pattern for cybersecurity work generally:

- **Isolate the layer** before trying to fix anything (guest OS vs. hypervisor vs. host network).
- **Prefer CLI tools over GUI** for diagnosing infrastructure issues — `VBoxManage` exposes state and controls the GUI doesn't surface clearly.
- **Verify systematically**, not just "did it load once" — each check (gateway → internet → DNS → tooling) rules out a different failure point.

---

*Part of the [Cybersecurity & Pentesting Lab Setup](../README.md) — Week 01, Networkwalks Academy Cybersecurity Professional Program (Batch B082).*