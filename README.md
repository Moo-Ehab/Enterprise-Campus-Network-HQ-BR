# Enterprise Campus Network – HQ & Branch

**Networks & Cybersecurity Final Project | 2025 – 2026**  
**IT Department – WE Applied Technology School**

[Download Packet Tracer (.pkt)](./Enterprise_Campus_Network_HQ_BR.pkt) · [40-Page Configuration Reference (PDF)](./Network_Configuration_Reference.pdf) · [IP Addressing & VLANs Guide (PDF)](./IP_Addressing_and_VLANs.pdf) · [Verification Screenshots](./Screenshots/)

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![OSPF Area 0](https://img.shields.io/badge/Routing-OSPF%20Area%200-0369A1?style=for-the-badge)
![HSRP & EtherChannel](https://img.shields.io/badge/HA-HSRP%20%2B%20LACP%20%2F%20PAgP-0F766E?style=for-the-badge)
![Layer 2 Hardening](https://img.shields.io/badge/Security-DAI%20%7C%20DHCP%20Snooping%20%7C%20ACL-047857?style=for-the-badge)

---

## Network Topology

![HQ & Branch Enterprise Campus Topology](./Screenshots/01-topology-hq-branch.png)

---

## Project Overview

Designed and implemented a full **multi-site enterprise campus network** in Cisco Packet Tracer connecting a **Headquarters (HQ)** and **Branch (BR)** across an OSPF-routed WAN core, featuring:
- **Hierarchical Three-Tier Design:** Core – Distribution – Access across both HQ and Branch sites.
- **High Availability & Redundancy:** Dual distribution switches per site with **HSRP** active/standby gateways, **Rapid PVST+**, and **EtherChannel** (**LACP** at HQ, **PAgP** at Branch).
- **Defense-in-Depth Security:** **Port Security** (sticky MAC + restrict violation), **DHCP Snooping**, **Dynamic ARP Inspection (DAI)**, **BPDU Guard**, **Extended ACL 100** protecting the Server Farm, and **SSH-only** remote management.

---

## Device Inventory (17 Network Devices + Infrastructure Servers)

| Site / Layer | Devices | Count | Role & Platform |
| :--- | :--- | :---: | :--- |
| **WAN Core** | `R1`, `R2`, `R3` | 3 | Cisco 2911 routers running OSPF Area 0 across `/30` point-to-point links |
| **HQ Core & Distribution** | `HQ-CORE`, `HQ-DSW1`, `HQ-DSW2` | 3 | Layer-3 Catalyst 3650 switches (SVIs, HSRP, LACP `Port-channel1`, ACL 100) |
| **HQ Access** | `HQ-ASW1` – `HQ-ASW5` | 5 | Catalyst 2960 switches serving Engineering, Management, Finance, IT/WLC, and Server LAN |
| **Branch Core & Distribution** | `BR-CORE`, `BR-DSW1`, `BR-DSW2` | 3 | Layer-3 Catalyst 3650 switches (SVIs, HSRP, PAgP `Port-channel1`, local DHCP pools) |
| **Branch Access** | `BR-ASW1` – `BR-ASW3` | 3 | Catalyst 2960 switches serving Maintenance, HR, and Sales departments |
| **Wireless & Servers** | `WLC 2504`, `DHCP`, `DNS`, `Syslog`, `NTP`, `FTP-TFTP` | 6 | Centralized network services (`10.10.10.0/24`) and HQ Wireless LAN Controller |

---

## VLAN & HSRP Addressing Architecture

| VLAN ID | Department / Role | Subnet | HSRP Virtual Gateway | Site |
| :---: | :--- | :--- | :--- | :--- |
| **10** | Engineers | `192.168.10.0/24` | `192.168.10.10` | HQ |
| **20** | Management | `192.168.20.0/24` | `192.168.20.10` | HQ |
| **30** | Finance | `192.168.30.0/24` | `192.168.30.10` | HQ |
| **40** | IT / WLC Management | `192.168.40.0/24` | `192.168.40.10` | HQ |
| **60** | Maintenance | `192.168.60.0/24` | `192.168.60.10` | Branch |
| **70** | HR | `192.168.70.0/24` | `192.168.70.10` | Branch |
| **80** | Sales | `192.168.80.0/24` | `192.168.80.10` | Branch |

> Full interface IP mappings (`10.20.20.x/30`, `105.100.50.0/30`, `205.200.100.0/30`, `20.20.20.0/30`, `30.30.30.0/30`) are documented in [IP_Addressing_and_VLANs.pdf](./IP_Addressing_and_VLANs.pdf), and complete running configurations for all 17 devices are in [Network_Configuration_Reference.pdf](./Network_Configuration_Reference.pdf).

---

## Key Features Implemented

### Infrastructure & Routing
- **Inter-VLAN Routing & HSRP:** SVI gateways on distribution switches with HSRP priority `110` + `preempt` on primary switches (`HQ-DSW1`, `BR-DSW1`) and standby failover on secondary switches (`HQ-DSW2`, `BR-DSW2`).
- **EtherChannel Aggregation:** **LACP** (`channel-group 1 mode active`) at HQ and **PAgP** (`channel-group 1 mode desirable`) at Branch.
- **OSPF Area 0:** Dynamic routing across WAN routers, HQ Core/Distribution, and Branch Core/Distribution.

### Security & Layer-2 Hardening
- **Port Security:** Sticky MAC learning with `restrict` violation mode on user access ports, plus unused trunk/access ports administratively shut down.
- **DHCP Snooping & DAI:** Enabled per VLAN on distribution and access switches with explicit `ip dhcp snooping trust` and `ip arp inspection trust` on trunk uplinks.
- **Spanning Tree Protection:** `Rapid-PVST+` with `PortFast` and `BPDU Guard` on all access ports.
- **Perimeter ACL (`ACL 100`):** Applied outbound on `HQ-CORE Gi1/0/4` protecting the `10.10.10.0/24` Server LAN (`deny icmp` & `deny tcp eq www`).
- **Hardened Management:** Local privilege-15 authentication (`NetAdmin`), encrypted MD5 `enable secret`, `service password-encryption`, console `logging synchronous`, and `transport input ssh` with 2-minute `exec-timeout`.

### Wireless, Management & Monitoring
- **Wireless:** Centralized `WLC 2504` (`192.168.40.100`) managing lightweight APs at HQ, plus per-department APs at Branch.
- **Centralized Services (`10.10.10.0/24`):** Dedicated **DHCP** (`ip helper-address 10.10.10.6`), **Syslog** (`10.10.10.7`), **NTP** (`10.10.10.8`), and **TFTP** configuration backups for all 17 devices.

---

## Verification & CLI Screenshots

### Distribution Switch EtherChannel (LACP) & DAI / DHCP Snooping (`HQ-DSW2`)
![HQ-DSW2 LACP DAI DHCP Snooping](./Screenshots/02-hq-dsw2-lacp-dai-dhcp-snooping.png)

### Access Switch Sticky Port-Security & BPDU Guard (`HQ-ASW4`)
![HQ-ASW4 Port Security](./Screenshots/03-hq-asw4-port-security-bpduguard.png)

### Centralized Syslog Telemetry
![Syslog Server Logs](./Screenshots/04-syslog-server-telemetry.png)

### TFTP Running-Config Backups (`R1`–`R3`, `HQ-*`, `BR-*`)
![TFTP Server Backups](./Screenshots/05-tftp-config-backups.png)

---

## Repository Structure

```text
.
├── Screenshots/
│   ├── 01-topology-hq-branch.png
│   ├── 02-hq-dsw2-lacp-dai-dhcp-snooping.png
│   ├── 03-hq-asw4-port-security-bpduguard.png
│   ├── 04-syslog-server-telemetry.png
│   └── 05-tftp-config-backups.png
├── Enterprise_Campus_Network_HQ_BR.pkt
├── IP_Addressing_and_VLANs.pdf
├── Network_Configuration_Reference.pdf
└── README.md
```

---

## Technologies Used

`Cisco IOS` · `VLANs` · `SVI` · `EtherChannel (LACP / PAgP)` · `HSRP` · `OSPF Area 0` · `Rapid-PVST+` · `Port Security` · `DHCP Snooping` · `Dynamic ARP Inspection (DAI)` · `Extended ACLs` · `WLC 2504` · `SSH` · `Syslog` · `NTP` · `TFTP`
