# college-campus-network-router

## 1. Overview
This network topology represents a basic college campus network designed using Cisco Packet Tracer. It connects different departments of a college through a central network switch and a router.

The network provides connectivity between four major campus sections:
- Computer Lab
- Library
- Department
- Management

## 2. Network Topology

The network consists of the following devices:

| Device | Quantity | Purpose |
|---|---:|---|
| Router (PT-1200) | 1 | Network routing |
| Switch (2960-24TT) | 1 | Connects network devices |
| PCs | 4 | End-user communication |

## 3. IP Addressing Configuration

Each department is assigned a separate subnet.

| Department | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Computer Lab | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Library | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Department | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| Management | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |

## 4. Network Configuration

1. Added one router and one Cisco 2960-24TT switch.
2. Connected the router to the central switch.
3. Connected four PCs to the switch.
4. Assigned individual IP addresses to each PC.
5. Configured the subnet mask as 255.255.255.0.
6. Assigned a default gateway to each department.
7. Organized the devices according to their respective campus sections.

## 5. Network Structure

The topology follows a **Star Topology**, where all end devices are connected to a central switch.

The switch acts as the central connection point, while the router is intended to provide communication between different networks.

## 6. Expected Outcome

- Individual IP addressing for each department.
- Centralized connectivity through a switch.
- Separate IP subnets for different campus sections.
- A structured network layout for a college environment.
- Inter-network communication when routing is properly configured.

## 7. Technologies Used

- Cisco Packet Tracer
- TCP/IP
- IPv4 Addressing
- Subnetting
- Star Topology
- Router and Switch Configuration

## 8. Conclusion

This topology demonstrates a basic college campus network connecting the Computer Lab, Library, Department, and Management sections. It provides an understanding of IP addressing, subnetting, network devices, and the fundamentals of campus network design.
