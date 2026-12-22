# 01 — Network Architecture

## Objective
Simulate an internal enterprise LAN with separate logical networks for Administration, IT, Employees, Guests, Servers, and Network Management.

## Devices
| Device | Model | Role |
|---|---|---|
| Nexora-R1 | Cisco 2911 | VLAN gateways and inter-VLAN routing |
| Nexora-SW1 | Cisco 2960-24TT | Admin, IT, and Employees access |
| Nexora-SW2 | Cisco 2960-24TT | Guest, Management, Employees, and Server access |
| Server0 | Server-PT | DHCP, DNS, HTTP |
| PC0–PC7 | PC-PT | Department endpoints |

## Links
- R1 Gi0/0 ↔ SW1 Gi0/1: 802.1Q trunk carrying VLANs 10, 20, 30, 40, 50, and 99.
- SW1 Gi0/2 ↔ SW2 Gi0/1: 802.1Q trunk carrying the same VLANs.
- Endpoints connect to FastEthernet access ports as documented in the VLAN plan.

## Design rationale
VLANs create separate broadcast domains. Router-on-a-stick provides Layer 3 communication through six tagged subinterfaces. Shared services reside in VLAN 50; VLAN 99 is reserved for management. An inbound ACL filters Guest VLAN traffic.

## Scope
Internal Packet Tracer simulation only. No Internet/WAN edge, NAT, wireless controller, redundant links, or production monitoring is included.
