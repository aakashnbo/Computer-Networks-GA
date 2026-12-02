# Smart Library Network Topology (Computer Networks Group Assignment)

## Overview
A multi-floor Smart Library Local Area Network (LAN) and WAN topology designed and simulated in **Cisco Packet Tracer** for **Taylor's University Library** (covering the **2nd to 5th floors**)[cite: 7, 8, 20]. The design integrates wired and wireless access, VLAN segmentation, Router-on-a-Stick inter-VLAN routing, DHCP, Access Control Lists (ACLs), basic device access security, and Internet of Things (IoT) smart-campus devices alongside external connectivity to the University Library Server and Payment Gateway Server[cite: 7, 8, 21, 22, 30, 32, 34].

## Floor & Functional Breakdown
* **2nd Floor (Rapid Service Hub):** High-speed transactions, circulation desk, self-service kiosks, RFID readers near the entrance, and wired e-payment terminals[cite: 9, 10, 15, 16].
* **3rd Floor (Collaborative Learning):** High-density student wireless coverage (designed for up to 100 simultaneous student devices across study zones and collaborative pods) plus Information Counter and kiosks[cite: 9, 11, 16].
* **4th Floor (Repository & Quiet Study):** Physical book stacks, catalog kiosks, enclosed staff offices, and quiet-study lighting and climate monitoring[cite: 9, 11, 17].
* **5th Floor (Central Operations):** Library management and administrative staff offices, quiet study areas, and IoT monitoring/control[cite: 9, 12, 18].

## Network Architecture & Key Features
* **Topology:** Extended Star (Hierarchical) topology with a central core router (`LIB_ROUTER` — Cisco 2911/K9) and core/floor switches (`Core_Switch`, `SW-2ND` to `SW-5TH` — Cisco Catalyst 2960 / Switch-PT)[cite: 12, 13, 19, 25, 26, 27, 28].
* **Inter-VLAN Routing:** Router-on-a-Stick sub-interfaces on `LIB_ROUTER` (`Gi0/1.10`, `Gi0/1.20`, `Gi0/1.30`, `Gi0/1.40`) with 802.1Q trunking across switches[cite: 21, 25, 26].
* **IP Addressing & DHCP:**
  * **VLAN 10 (`STAFF` — `192.168.10.0/24`):** Staff PCs, Admin PC, and network printers (DHCP with reserved/excluded addresses)[cite: 13, 15, 17, 22].
  * **VLAN 20 (`STUDENT` — `192.168.20.0/24`):** Student laptops and wireless access points (DHCP)[cite: 13, 15, 16, 17, 18].
  * **VLAN 30 (`LIB_SERVICES` — `192.168.30.0/24`):** Self-service kiosks and e-payment terminals (static IPs / DHCP scope)[cite: 13, 14, 15, 16, 17, 18, 24, 25].
  * **VLAN 40 (`IOT` — `192.168.40.0/24`):** Remote IoT Server (`192.168.40.10`), IoT gateways, IP cameras, RFID readers, temperature monitors, and smart LEDs[cite: 13, 15, 16, 17, 18, 28, 29].
* **Security & Access Control:**
  * Router ACLs (`STUDENT_FILTER` and `IOT_FILTER`) on `LIB_ROUTER` to isolate payment and IoT segments while allowing permitted catalog, management, and Internet traffic[cite: 30, 31, 32].
  * Device access hardening (`enable secret`, console password, and `service password-encryption`) on `LIB_ROUTER`, `ISP_ROUTER`, and `Core_Switch`[cite: 34, 35].
* **External Connectivity:** WAN link (`10.10.10.0/30`) via `ISP_ROUTER` with static routing and external server subnet (`10.20.0.0/24`) hosting the University Library Server (`10.20.0.10`) and Payment Gateway Server (`10.20.0.11`)[cite: 14, 15, 21, 33, 34].

## Repository Contents
* `GA.bak` – Cisco Packet Tracer network simulation file[cite: 3, 20]
* `CN_GA_E.pdf` – Full technical report covering physical space design, topology, IP addressing plan, device configurations, and connectivity verification[cite: 5, 7, 13, 20, 35]
* `README.md` – Project overview and documentation
