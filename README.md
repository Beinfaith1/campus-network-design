# Unity University Campus Network Design

A full campus network designed and simulated in Cisco Packet Tracer for Unity University's Gerji Campus. Built as a group academic project for the Wireless Communication course.

---

## My Contributions

- **Network Testing & Verification** — executed all simulation tests in Cisco Packet Tracer covering DHCP, AP registration, wireless connectivity, inter-VLAN routing, WLC access, and guest isolation
- **Project Documentation** — wrote the full technical documentation covering architecture, device inventory, IP addressing, VLAN design, configuration steps, and test results

---

## Project Overview

The network integrates wired and wireless infrastructure across multiple campus zones including laboratories, administrative offices, a cafeteria, executive offices, and a server room. It follows a hierarchical three-layer architecture with VLANs, inter-VLAN routing, a Wireless LAN Controller (WLC), and multiple SSIDs for secure campus-wide connectivity.

Simulated and tested using **Cisco Packet Tracer 8.2.2**.

---

## Network Architecture

Three-layer hierarchical design:

- **Core Layer** — Core-SW1 (Layer 3 routing) and Core-SW2 (redundant), connected via EtherChannel (LACP)
- **Distribution Layer** — Distribution-SW aggregating uplinks from access switches and WLC
- **Access Layer** — Access-SW1 (labs, cafeteria) and Access-SW2 (admin, executive, server room)
- **Wireless Layer** — Cisco WLC-2504 managing 11 LAP-3702i access points via CAPWAP

---

## Device Inventory

| Device | Model | Qty |
|---|---|---|
| Core Switch | Cisco 3560-24PS | 2 |
| Distribution Switch | Cisco 3560-24PS | 1 |
| Access Switch | Cisco 3560-24PS | 2 |
| Wireless LAN Controller | Cisco WLC-2504 | 1 |
| Access Point | Cisco LAP-3702i | 11 |
| DHCP Server | Server-PT | 1 |

---

## VLAN Design

| VLAN ID | Name | Purpose | Subnet |
|---|---|---|---|
| 10 | Management | APs, WLC, DHCP server | 192.168.10.0/24 |
| 20 | Corporate | Staff wired and wireless | 192.168.20.0/24 |
| 30 | Unity-X | Unity-X department users | 192.168.30.0/24 |
| 40 | Unity-Y | Unity-Y department users | 192.168.40.0/24 |
| 50 | Guest | Visitor wireless (isolated) | 192.168.50.0/24 |

---

## Wireless Network (SSIDs)

| SSID | VLAN | Security | Notes |
|---|---|---|---|
| Unity-Corp | 20 | WPA2-PSK | Staff wireless |
| Unity-X | 30 | WPA2-PSK | Unity-X users |
| Unity-Y | 40 | WPA2-PSK | Unity-Y users |
| Unity-Guest | 50 | WPA2-PSK | Client isolation enabled |
| Unity-Mgmt | 10 | WPA2-PSK | Hidden SSID, admin only |

---

## Key Configurations

- **Inter-VLAN Routing** — Layer 3 switching on Core-SW1 using SVIs as default gateways per VLAN
- **DHCP Relay** — Single DHCP server at 192.168.10.200 serving all VLANs via `ip helper-address`
- **EtherChannel** — LACP Port-Channel 1 between Core-SW1 and Core-SW2 for redundancy
- **Trunking** — 802.1Q trunk on all inter-switch links carrying VLANs 10, 20, 30, 40, 50
- **WLC** — Cisco WLC-2504 managing all 11 APs via CAPWAP with FlexConnect enabled

---

## Testing & Verification

All tests executed in Cisco Packet Tracer simulation:

| Test | Method | Expected Result |
|---|---|---|
| DHCP Binding | `show ip dhcp binding` on Access-SW1 | APs receive IPs from VLAN10 pool |
| AP Registration | WLC Web GUI → All APs | All 11 APs show Status: Registered |
| Wireless Connectivity | Test-Laptop connects to Unity-Corp SSID | Receives DHCP IP from VLAN20 (192.168.20.x) |
| Inter-VLAN Routing | Ping PC-Corp (VLAN20) → PC-Y (VLAN40) | Successful ping via Core-SW1 |
| WLC GUI Access | Mgmt-PC → https://192.168.10.5 | WLC GUI loads, login successful |
| Guest Isolation | Two devices on Unity-Guest SSID | Devices cannot communicate with each other |

---

## Project Files

| File | Description |
|---|---|
| `Unity_University_Campus_Network_Documentation.docx` | Full technical documentation |
| `campus_network.pkt` | Cisco Packet Tracer simulation file (open with Packet Tracer 8.2.2+) |

---

**Course:** Wireless Communication  
**Institution:** Unity University, Department of Computer Science  
**Team Size:** 6 members  
**Date:** May 2026
