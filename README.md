# Malcolm's Family Network - Cisco Packet Tracer Project

## Overview

This project implements a complete enterprise-style network infrastructure in Cisco Packet Tracer based on the fictional Wilkerson family from *Malcolm in the Middle*.

The network demonstrates practical networking concepts including:

* VLSM subnetting
* Static routing
* Dynamic routing using RIPv2
* Hybrid routing architecture
* Router-based DHCP
* Server-based DHCP
* DNS services
* Web hosting
* Email services
* Floating static routes for redundancy
* Point-to-point WAN connectivity

The network was designed as part of a Computer Networks course project.

---

## Network Architecture

### Base Network

```text
10.14.0.0/16
```

The network address was derived from the student ID:

```text
23101314 → Last two digits = 14
Base Network = 10.14.0.0/16
```

---

## Network Zones

| Zone                       | Network        |
| -------------------------- | -------------- |
| Malcolm's School Lab       | 10.14.0.0/22   |
| Francis's Military Academy | 10.14.4.0/23   |
| Dewey's Creative Lab       | 10.14.6.0/23   |
| Reese's Kitchen Zone       | 10.14.8.0/24   |
| Hal's Workplace            | 10.14.9.0/25   |
| Family Home Network        | 10.14.9.128/27 |

---

## Routing Technologies Used

### Static Routing

Implemented between:

* Home ↔ Francis
* Home ↔ Dewey

### Default Routing

Configured on:

* R_Home
* R_Francis
* R_Dewey

### Floating Static Routing

Provides backup connectivity between:

```text
Home → Dewey
```

Primary path:

```text
Home → Dewey
```

Backup path:

```text
Home → Malcolm → Dewey
```

### Dynamic Routing (RIPv2)

Routers running RIPv2:

* R_Malcolm
* R_Reese
* R_Hal

Features:

* Version 2
* No Auto-Summary
* Route Advertisement
* Static Route Redistribution

---

## DHCP Implementation

### Router-Based DHCP

| Router    | Network      |
| --------- | ------------ |
| R_Malcolm | 10.14.0.0/22 |
| R_Reese   | 10.14.8.0/24 |

### Server-Based DHCP

| DHCP Server  | Network      |
| ------------ | ------------ |
| DHCP_Francis | 10.14.4.0/23 |
| DHCP_Hal     | 10.14.9.0/25 |
| Server_Dewey | 10.14.6.0/23 |

---

## Network Services

### DNS and Web Server

**WilkersonHub**

```text
IP: 10.14.9.130
```

Services:

* DNS Resolution
* Web Hosting

Website:

```text
www.wilkersonhub.com
```

---

### Email Services

#### Malcolm Email Server

```text
IP: 10.14.0.2
Domain: malcolm.lab
```

#### Dewey Email Server

```text
IP: 10.14.6.2
Domain: dewey.lab
```

---

## WAN Connections

Point-to-point serial links use /30 subnetting.

Connections include:

* Home ↔ Malcolm
* Home ↔ Francis
* Home ↔ Dewey
* Malcolm ↔ Hal
* Malcolm ↔ Reese
* Malcolm ↔ Dewey
* Francis ↔ Reese

---

## Key Networking Concepts Demonstrated

* Variable Length Subnet Masking (VLSM)
* Classless Addressing
* RIP Version 2
* Route Redistribution
* Static Routing
* Floating Static Routing
* Default Routing
* DHCP Relay Agent (ip helper-address)
* DNS Configuration
* Email Services
* Enterprise Network Design
* Fault Tolerance and Redundancy

---

## Project Files

```text
├── Malcolm_Family_Network.pkt
├── Network_Topology.png
├── Malcolm_Network_Report.pdf
└── README.md
```

---

## Learning Outcomes

This project demonstrates practical implementation of:

* IP addressing and subnetting
* Enterprise network design
* Routing protocol configuration
* DHCP deployment strategies
* DNS and application services
* Network redundancy techniques
* Cisco router and switch configuration

---

## Software Used

* Cisco Packet Tracer
* Cisco IOS CLI

---

## Authors

* **Shiva Prasad Sarkar** (23101302)
* **Aditi Roy Adri** (23101314)

---

## License

This project is intended for educational and academic purposes.
