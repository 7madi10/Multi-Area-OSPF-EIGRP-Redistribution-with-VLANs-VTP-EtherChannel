# Multi-Area-OSPF-EIGRP-Redistribution-with-VLANs-VTP-EtherChannel
# Multi-Area OSPF & EIGRP Redistribution with VLANs, VTP & EtherChannel

## 📌 Overview
This project presents a simulated enterprise network topology in **Cisco Packet Tracer** combining **Multi-Area OSPF** and **EIGRP** via **Mutual Route Redistribution** on the ASBR. It integrates **VLAN segmentation**, **Inter-VLAN Routing**, **VTP** domain propagation, and **EtherChannel** link aggregation to increase bandwidth and improve network performance[cite: 9, 10].

---

## 🖼️ Network Topology
![image](image.png)

---

## 🛠️ What Was Implemented
* **Network Hardware & Cabling:** Built using **Cisco 2911 routers** (with **HWIC-2T** serial interface cards for serial links), **Cisco 2960 switches** for local access switching, and standard **PCs** as end devices. Used **Serial cables** between routers, **Copper Cross-Over cables** for switch-to-switch links, and **Copper Straight-Through cables** for router-to-switch and switch-to-PC connections[cite: 9, 10].
* **Multi-Area OSPF & EIGRP Redistribution:** Configured **OSPF** across multiple areas (`Area 0`, `Area 1`, and `Area 2`) and **EIGRP** across the EIGRP side, with bidirectional **route redistribution** on the **ASBR** router so routes are shared across both routing protocols[cite: 9, 10].
* **VLANs, Inter-VLAN Routing & VTP:** Configured **VLAN 10, VLAN 20, and VLAN 30** with **802.1Q trunking** and router sub-interfaces (**Router-on-a-Stick**) for Inter-VLAN routing. Used **VTP** (`cls` domain) with **Server** switches and **Client** switches to propagate VLAN definitions consistently without manually recreating them on every switch[cite: 9, 10].
* **EtherChannel (Link Aggregation):** Bundled switch links into **Port-channel / EtherChannel** groups with trunking to boost bandwidth and improve link resilience and overall network performance[cite: 9, 10].

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations for all routers and switches, you can view them in the separate configuration file here: 👉 [config](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
