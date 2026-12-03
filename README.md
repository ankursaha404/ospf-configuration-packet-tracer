# OSPF Configuration Using Cisco Packet Tracer

## Project Overview

This project demonstrates the configuration of **Open Shortest Path First (OSPF)**, a dynamic routing protocol, using Cisco Packet Tracer.

The network consists of two Router-PT devices connected through a serial link. Each router connects to a separate Local Area Network (LAN) containing one switch and two PCs.

The main objective is to establish communication between the two LANs using OSPF dynamic routing.

## Network Topology

![OSPF Network Topology](screenshots/ospf-topology.png)

## Network Devices

| Device | Quantity |
|---|---:|
| Router-PT | 2 |
| Cisco 2960 Switches | 2 |
| PCs | 4 |
| Serial Connections | 1 |
| Ethernet Connections | 6 |

## IP Addressing Scheme

### Router Configuration

| Router | Interface | IP Address |
|---|---|---|
| Router0 | FastEthernet0/0 | 192.168.1.4 |
| Router0 | Serial2/0 | 192.168.3.1 |
| Router1 | FastEthernet0/0 | 192.168.2.4 |
| Router1 | Serial2/0 | 192.168.3.2 |

### PC Configuration

| PC | IP Address |
|---|---|
| PC0 | 192.168.1.1 |
| PC1 | 192.168.1.2 |
| PC2 | 192.168.2.1 |
| PC3 | 192.168.2.2 |

### Network Segments

| Network | Network Address |
|---|---|
| LAN 1 | 192.168.1.0/24 |
| LAN 2 | 192.168.2.0/24 |
| Router-to-Router Link | 192.168.3.0/24 |

## Routing Protocol: OSPF

**OSPF (Open Shortest Path First)** is a link-state dynamic routing protocol that allows routers to exchange routing information and determine the best paths to destination networks.

In this project:

- OSPF is configured on both routers.
- Both routers exchange routing information through the serial connection.
- Each router learns about the remote LAN dynamically.
- PCs from different LANs can communicate through the routers.

## Testing and Verification

The following Cisco IOS commands can be used to verify the OSPF configuration:

**1. Check the routing table**
```bash
show ip route
```

**2. Check OSPF neighbors**
```bash
show ip ospf neighbor
```

**3. Verify OSPF protocol configuration**
```bash
show ip protocols
```

**4. Test connectivity**

Use the `ping` command to test communication between PCs on different networks.

Example:
```bash
ping 192.168.2.1
```

Run this command from PC0 to test connectivity with PC2.

## How to Run This Project

1. Download the `.pkt` file from this repository.
2. Install and open Cisco Packet Tracer.
3. Open the downloaded Packet Tracer file.
4. Inspect the network topology and device configurations.
5. Test connectivity between PCs using the ping command.

## Tools and Technologies

- Cisco Packet Tracer
- Router-PT
- OSPF Dynamic Routing
- IPv4 Addressing
- LAN Networking
- Serial Communication
- Cisco IOS CLI

## Project Structure

```text
ospf-configuration-packet-tracer/
│
├── README.md
│
├── packet-tracer/
│   └── ospf-lab.pkt
│
└── screenshots/
    └── ospf-topology.png
```

## Author

**Ankur Saha**

---

*This project was created for networking practice and learning purposes.*
