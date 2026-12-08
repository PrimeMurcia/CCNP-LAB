
# Multi-Domain Hybrid Routing Lab (Static, OSPF, & EIGRP)

A GNS3 network topology demonstrating end-to-end enterprise connectivity across three distinct routing domains—**Static Routing**, **OSPF**, and **EIGRP**—integrated via route redistribution and VLAN segmentation[cite: 1].

## 📖 Project Overview

This lab simulates a multi-site corporate network divided into two core regions connected over a central WAN transit link[cite: 1]:
* **Set A (Left Site — Static Routing):** Consists of routers `R1`, `R2`, and `R3` arranged in a triangular full-mesh topology, utilizing static routes for internal reachability[cite: 1].
* **Core Transit (OSPF):** Connects Autonomous System Boundary Routers (ASBRs) `R3` and `R5` across a point-to-point `/30` backbone link running OSPF[cite: 1].
* **Set B (Right Site — Dynamic EIGRP):** Consists of routers `R4`, `R5`, and `R6` in a triangular topology running EIGRP for dynamic internal path selection[cite: 1].

---

## 🗺️ Network Topology

> *Place your topology screenshot in an `images/` directory and link it below:*
> <img width="903" height="535" alt="image" src="https://github.com/user-attachments/assets/b531f063-9a64-4caf-948a-3f6fd641e637" />


### Architecture Highlights
* **Routers:** 6 Cisco IOS routers (`R1` – `R6`)[cite: 1]
* **Switches:** 6 EtherSwitch modules (`ESW1` – `ESW6`) providing Layer 2 VLAN access[cite: 1]
* **Endpoints:** 4 Virtual PCs (`PC1` – `PC4`) assigned to dedicated access VLANs[cite: 1]
* **Inter-Router Links:** Point-to-point `/30` subnets from the `10.0.45.0/24` address block[cite: 1]


## ⚙️ Key Technologies & Implementation Details

1. **Static Routing (Set A: `R1`, `R2`, `R3`)**[cite: 1]
   * Configured with explicit next-hop static routes for all `192.168.1.0/24`–`192.168.3.0/24` LANs and point-to-point transit links[cite: 1].
   * `R1` and `R2` use default or summary routes pointing toward `R3` (`10.0.45.2` and `10.0.45.5`) to reach OSPF and EIGRP networks[cite: 1].
2. **OSPF Transit Backbone (`R3` ↔ `R5`)**[cite: 1]
   * Runs single-area OSPF (`Area 0`) across `10.0.45.24/30`[cite: 1].
   * `R3` redistributes static and connected routes into OSPF; `R5` performs mutual redistribution between OSPF and EIGRP.
3. **Dynamic EIGRP (Set B: `R4`, `R5`, `R6`)**[cite: 1]
   * Configured with `no auto-summary` across all internal `10.0.45.12/30`–`10.0.45.20/30` links and local LAN interfaces[cite: 1].
   * `R5` injects external OSPF/Static routes into EIGRP using appropriate seed metrics (`bandwidth`, `delay`, `reliability`, `load`, `MTU`).
4. **VLAN & Trunking Configuration (`ESW1` – `ESW6`)**[cite: 1]
   * Switch uplinks (`f1/15`) to router interfaces (`g3/0` / `g5/0`) operate as 802.1Q trunks (or access ports if routed directly on physical interfaces)[cite: 1].
   * Host-facing ports (`f1/14`) are configured as `switchport mode access` assigned to their respective VLANs[cite: 1].

---

## 🚀 Getting Started

### Prerequisites
* **GNS3** (v2.2 or later)
* **Cisco IOS Image** supporting GigabitEthernet interfaces (e.g., `c7200` or `vIOS-L2/L3`) and EtherSwitch module (`NM-16ESW`)
* **VPCS** (Virtual PC Simulator) for endpoint testing[cite: 1]

### Installation & Setup
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<repo-name>.git
   cd <repo-name>
