# Enterprise Network Design using Cisco Packet Tracer

## Overview

This project demonstrates the design and implementation of a scalable enterprise network using Cisco Packet Tracer. The network is built using multiple routers, LAN segments, and servers, with efficient IP address allocation using Variable Length Subnet Masking (VLSM).

The objective of this project is to simulate a real-world enterprise network environment with proper subnetting, routing, and end-to-end connectivity.

## Objectives

* Design a multi-router enterprise network
* Apply VLSM subnetting based on host requirements
* Configure LAN and WAN connectivity
* Ensure full communication between all devices
* Perform network testing and troubleshooting


## Network Topology
<p align="center">
  <img src="screenshots/topology.png" width="700"/>
</p>

The network consists of:

* 6 interconnected routers
* Multiple LAN networks with different host capacities
* WAN links using serial connections
* End devices including PCs, laptops, and printers
* Servers including DNS, Web, and Email servers
  

## Subnetting Strategy

VLSM was used to efficiently allocate IP addresses:

* /23 → Large networks (500 hosts)
* /24 → Medium networks (250 hosts)
* /25 → Smaller networks (120 hosts)
* /29 → WAN links (point-to-point)

This approach minimized IP wastage while maintaining scalability.


## Key Features

* Multi-router topology with WAN connectivity
* Efficient IP address allocation using VLSM
* Proper subnet planning based on host requirements
* End-to-end connectivity across all networks
* Integration of servers (Web, DNS, Email)


## Testing and Verification

Connectivity was verified using ICMP ping tests between devices across different networks.

<p align="center">
  <img src="screenshots/ping.png" width="600"/>
</p>

* Successful communication confirmed correct routing and addressing
* Initial 25% packet loss observed due to ARP resolution
* Subsequent tests showed stable connectivity


## Project Structure

```
enterprise-network-design-packet-tracer/
│
├── enterprise-network-topology.pkt
├── README.md
│
├── docs/
│   └── report.pdf
│
└── screenshots/
    ├── topology.png
    └── ping.png
```


## Tools Used

* Cisco Packet Tracer
* Git & GitHub
* Microsoft Word / PDF


## What I Learned

* Practical implementation of VLSM subnetting
* Router interface configuration and IP addressing
* WAN and LAN integration in enterprise networks
* Troubleshooting connectivity issues
* Network testing using ping and traceroute


## Future Improvements

- Implement dynamic routing protocols such as OSPF to replace static routing and improve scalability  
- Introduce VLAN segmentation to separate departments and reduce broadcast traffic  
- Configure DHCP services for automatic IP address assignment instead of manual configuration  
- Apply Access Control Lists (ACLs) to enhance network security and restrict unauthorized access  
- Add redundancy using multiple paths and failover mechanisms to improve network reliability  
- Implement network monitoring tools to track traffic and detect failures  
- Optimize routing paths to reduce latency across multiple networks  


## Author

Jasmine Thapaliya

