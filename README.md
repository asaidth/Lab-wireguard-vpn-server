# Lab-wireguard-vpn-server
Implementing a VPN server with WireGuard on Ubuntu Server (VirtualBox) using NAT Port Forwarding and public key cryptography.

# description
This repository documents the implementation of a virtual private network (VPN) using the WireGuard protocol. The main objective was to establish a secure and encrypted connection between a host machine (Windows) and a virtualized server (Ubuntu 24.10) configured behind a NAT.

# Technical specifications
* **Server OS:** Ubuntu 24.10 (VirtualBox VM)
* **Client OS:** Windows 11
* **VPN Protocol:** WireGuard
* **Encryption:** Curve25519 (Elliptic Curve Cryptography)
* **Networking:** NAT with Port Forwarding (UDP 51820)

## Networking Architecture
Since the Ubuntu Server is behind a **VirtualBox NAT adapter**, it is not directly reachable from the outside world. To solve this, I implemented **Port Forwarding** to map the host's UDP port `51820` to the VM's internal IP.

> **Key Learning:** Understanding that the VPN "Endpoint" must point to `127.0.0.1` (localhost) on the Windows client to trigger the VirtualBox port-forwarding engine.

## Visual evidence 
* Server-Side Configuration.
  The WireGuard interface was manually configured using the following parameters:
  <img width="578" height="210" alt="Captura de pantalla 2026-05-09 034359" src="https://github.com/user-attachments/assets/7c51ef88-efc0-4a23-984d-b34d8fe28574" />
* Client-side connection.
  Initial state showing the handshake protocol and endpoint configuration:
  <img width="656" height="538" alt="Captura de pantalla 2026-05-09 141456" src="https://github.com/user-attachments/assets/9e0b6bcb-c434-44ed-9b95-40979a87a684" />
* Successful Data Transfer.
Final verification of the tunnel using the `wg show` command, demonstrating active data throughput.
<img width="562" height="303" alt="Captura de pantalla 2026-05-09 041232" src="https://github.com/user-attachments/assets/f898015f-4bbd-478e-ad73-083ad44a3e3c" />

## Key Findings

* Network Troubleshooting: Diagnosing and resolving connectivity issues related to incompatible firewall rules and cryptographic keys.

* Virtualized Infrastructure:Managing network communication between host and guest operating systems through port forwarding.

* Security Priority: Implementing modern VPN standards (WireGuard) using industry-leading encryption protocols.

## Academic Context
This project was developed as part of my professional development at **UTP (Technological University of Panama)**.
