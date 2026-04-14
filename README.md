# Wide-Net-Core-The-Interconnected-Enterprise


<img width="1790" height="784" alt="Screenshot 2026-04-14 093030" src="https://github.com/user-attachments/assets/1f0d85aa-20d1-428c-b876-39ccf9719fb0" />

# Wide-Net Core: The Interconnected Enterprise 🌐

## 📌 Project Overview
**Wide-Net Core** is a comprehensive enterprise network simulation designed to demonstrate advanced WAN connectivity between two major geographical regions (Cairo HQ and Alexandria Branch). The project showcases a scalable, high-availability infrastructure using industry-standard protocols to ensure seamless communication across 8 distinct functional branches.

## 🚀 Key Features
- **Dynamic Routing:** Implemented **OSPF (Open Shortest Path First)** to manage traffic and calculate the fastest paths between 8 routers.
- **Automated IP Management:** Configured dedicated **DHCP Pools** for each branch to handle 80+ hosts automatically.
- **Scalable WAN Backbone:** Robust Serial links connecting the main data centers and regional offices.
- **Departmental Isolation:** Structured network segments for Data Centers, Engineering, Finance, Sales, and Logistics.
- **High Availability:** Redundant vertical links to ensure network resilience.

## 🛠️ Technical Stack
- **Simulation Tool:** Cisco Packet Tracer
- **Routing Protocol:** OSPF (Single Area)
- **Services:** DHCP, ICMP (Connectivity Testing)
- **Devices:** 2911 Routers, 2960 Switches, Servers, PCs, Laptops, and IP Printers.

## 📐 Network Topology
The network is divided into two main regions:
1. **Region A (Cairo HQ):** Focuses on core services like the Main Data Center and Engineering DevOps.
2. **Region B (Alexandria Branch):** Focuses on operational departments like Sales, Creative Design, and Logistics.

## 📸 Screenshots
*(Add your project screenshot here to make it look professional)*

## 🚦 How to Test
1. Open the `.pkt` file in Cisco Packet Tracer.
2. Wait for OSPF convergence (until all links turn green).
3. Select any PC/Laptop and try to `ping` a server in the opposite region.
4. Verify that devices are receiving IP addresses automatically via DHCP.
