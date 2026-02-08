# CCNA-Configuring-Serial-Interfaces
Configured Serial Interfaces on 2 Routers
# Configuring Serial Interfaces (HDLC & PPP) – Cisco Packet Tracer

## Overview
This project demonstrates the configuration and validation of a point-to-point WAN serial connection between two Cisco routers using Cisco Packet Tracer. The lab includes physical module installation, serial cabling, IP addressing, default HDLC operation, PPP encapsulation, and Layer 2 troubleshooting.

The final configuration was validated using Packet Tracer’s built-in assessment engine.

---

## Objectives
- Install serial interface modules on Cisco routers
- Configure and verify point-to-point serial connectivity
- Understand default HDLC encapsulation behavior
- Change serial encapsulation to PPP and verify Layer 2 operation
- Validate configurations using IOS verification commands

---

## Network Topology
- Two Cisco routers (R1 and R2)
- Serial connection: Serial0/0/0 ↔ Serial0/0/0
- Point-to-point /30 addressing

**Addressing Scheme:**
| Device | Interface | IP Address |
|------|----------|-----------|
| R1 | Serial0/0/0 | 192.168.2.1/30 |
| R2 | Serial0/0/0 | 192.168.2.2/30 |

---

## Implementation Summary

### 1. Hardware Installation
- Installed HWIC-2T serial modules in Slot 0 on both routers
- Verified correct interface numbering (Serial0/0/0)

### 2. Serial Connectivity
- Connected routers using a serial cable (DCE/DTE concept)
- Enabled interfaces using `no shutdown`

### 3. IP Configuration
- Assigned /30 IP addresses suitable for point-to-point WAN links
- Verified interface status using `show ip interface brief`

### 4. HDLC Verification
- Confirmed default Cisco HDLC encapsulation
- Verified end-to-end connectivity using ICMP

### 5. PPP Encapsulation
- Reconfigured serial interfaces to PPP
- Verified successful PPP negotiation (LCP and IPCP)
- Restored full connectivity

---

## Key Verification Commands
```text
show ip interface brief
show interface serial0/0/0
show running-config interface serial0/0/0
ping <remote-ip>
