# Enterprise Campus Network – HQ & Branch  
**Networks & Cybersecurity Final Project | 2025 - 2026**

**IT Department – Applied Technology**

## 📋 Project Overview
Designed and implemented a full **multi-site enterprise network** using Cisco Packet Tracer, including:
- Hierarchical design (Core – Distribution – Access)
- Full redundancy and high availability
- Advanced security features

## ✨ Key Features Implemented

### 🛠️ Infrastructure & Routing
- **VLANs & VTP v2** (Server/Client mode)
- **Inter-VLAN Routing** using SVIs on Multilayer Switches
- **EtherChannel** (LACP at HQ + PAgP at BR)
- **HSRP** (First-Hop Redundancy) – Active/Standby per VLAN
- **OSPF Area 0** (Dynamic routing between HQ, Branch & Routers)

### 🔐 Security & Protection
- **Port Security** (Sticky MAC + different violation modes)
- **DHCP Snooping + Dynamic ARP Inspection (DAI)**
- **Unused ports shutdown**
- **Named Extended ACL** protecting Server Farm
- **SSH only** remote access (2048-bit RSA keys)

### 📡 Wireless
- **HQ**: Wireless LAN Controller (WLC) + Lightweight APs
- **Branch**: Standalone Access Points (per VLAN)

### 🧰 Management & Monitoring
- Centralized **DHCP** (HQ + BR)
- **Syslog Server**
- **NTP** time synchronization
- **TFTP** automatic configuration backup

## 🖼️ Screenshots & Verification
All verification screenshots are available in the [Screenshots](Screenshots/) folder.


## 🛠️ Technologies Used
Cisco IOS • VLAN • VTP • EtherChannel • HSRP • OSPF • RSTP • Port Security • DHCP Snooping • DAI • ACL • WLC • SSH • Syslog • NTP • TFTP

---

**Made with ❤️ for the Networks & Cybersecurity Course**
