# Task 1: Foundation & Environment Setup

Cybersecurity fundamentals and an isolated practice lab (Days 1–12).

## Lab
| Machine | Role | Network |
|---|---|---|
| Kali Linux | Attacker | Host-Only |
| Metasploitable2 | Target | Host-Only |

## Contents
- [Notes](notes/fundamentals.md)
- [Linux cheat sheet](notes/linux-cheatsheet.md)
- [Lab setup report](report/lab-setup-report.md)
- `screenshots/`: proof of my setup

## Setup steps
1. Install VirtualBox.
2. Import the Kali Linux VirtualBox image from kali.org.
3. Download Metasploitable2, create a VM (Linux, Ubuntu 32-bit) and attach the existing `.vmdk` disk.
4. Set both VMs' adapter to **Host-Only**. Never expose Metasploitable2 to the internet or a bridged network.
5. Run `ip a` on both (`ifconfig` on Metasploitable2), then `ping -c 4 <target-ip>` from Kali.
6. Capture that ping in Wireshark on the Host-Only interface with filter `icmp`.

Tip: to install packages on Kali, temporarily add a second NAT adapter.

