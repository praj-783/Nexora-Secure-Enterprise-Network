# Nexora Technologies — Secure Enterprise Network

A Cisco Packet Tracer enterprise LAN simulation demonstrating department-based network segmentation, inter-VLAN routing, core network services, secure device management, and guest access restrictions.

## Actual Cisco Packet Tracer implementation

The screenshot below is the actual Cisco Packet Tracer workspace captured during the manual build of this lab. It shows the implemented device layout and cabling in Packet Tracer, providing visual evidence of the hands-on simulation.

![Actual Cisco Packet Tracer workspace — Nexora enterprise network](screenshots/01-packet-tracer-workspace.png)

*Figure 1. Actual Packet Tracer workspace captured during implementation.*

## Network topology

![Nexora enterprise network topology](diagrams/network-topology.png)

The lab uses one Cisco 2911 router, two Cisco 2960-24TT switches, eight PCs, and one Server-PT. Router-on-a-stick provides the default gateways for six VLANs. The router-to-switch and inter-switch links use 802.1Q trunks.

## VLAN and IP addressing plan

| VLAN | Department | Network | Default gateway |
|---:|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | EMPLOYEES | 192.168.30.0/24 | 192.168.30.1 |
| 40 | GUEST | 192.168.40.0/24 | 192.168.40.1 |
| 50 | SERVERS | 192.168.50.0/24 | 192.168.50.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

Server0 uses the static address 192.168.50.10/24. Switch management addresses are SW1 192.168.99.2 and SW2 192.168.99.3.

## Implemented features

- Six VLANs with 802.1Q trunk links.
- Router-on-a-stick inter-VLAN routing.
- DHCP pools on Server0 with DHCP relay on client VLANs.
- DNS record `www.nexora.local` and an HTTP intranet page.
- SSHv2 remote management for the router and both switches.
- Sticky MAC port security on access ports, with one MAC address allowed per port and violation mode set to `restrict`.
- Guest ACL allowing DHCP, DNS, and HTTP access to Server0 while blocking access to internal VLANs.

## Validation highlights

- All six router subinterfaces were verified up/up.
- DHCP leases were confirmed in VLANs 10, 20, 30, 40, and 99; Server0 is statically addressed in VLAN 50.
- SSH access from the management VLAN was tested successfully against R1, SW1, and SW2.
- Port-security tables showed four sticky MAC entries on SW1 and five on SW2, with zero violations at capture time.
- Guest PC4 was blocked from the tested Admin and IT endpoints and successfully opened the permitted internal website.
- Admin PC0 successfully pinged IT PC1 (4/4 replies, 0% loss).

## Project files

```text
Nexora-Secure-Enterprise-Network/
├── README.md
├── packet-tracer/
│   └── Nexora_Secure_Enterprise_Network.pkt
├── screenshots/
│   ├── 01-packet-tracer-workspace.png
│   ├── 02-vlan-configuration-switch1.png
│   ├── 03-vlan-configuration-switch2.png
│   ├── 04-router-on-a-stick-configuration.png
│   ├── 05-ssh-router-verification.png
│   ├── 06-ssh-switch1-verification.png
│   ├── 07-ssh-switch2-verification.png
│   ├── 08-port-security-switch1.png
│   ├── 09-port-security-switch2.png
│   ├── 10-guest-acl-rules.png
│   ├── 11-guest-acl-interface-application.png
│   ├── 12-guest-ip-configuration.png
│   ├── 13-guest-internal-network-block-test.png
│   ├── 14-guest-approved-website-access.png
│   └── 15-internal-inter-vlan-connectivity-test.png
├── diagrams/
│   ├── network-topology.png
│   ├── network-topology.svg
│   └── network-topology.dot
└── documentation/
    ├── 01-network-architecture.md
    ├── 02-vlan-ip-addressing.md
    ├── 03-network-services.md
    ├── 04-security-implementation.md
    └── 05-testing-and-validation.md
```

## Screenshot evidence

The [screenshots folder](screenshots/) contains the implementation and verification evidence in a numbered sequence. The [documentation folder](documentation/) contains the detailed architecture, addressing, services, security, and testing notes.

## Scope and limitations

This is an internal Packet Tracer lab simulation, not a production deployment. No Internet/WAN connectivity or NAT is configured. Packet Tracer's default `serverPool` entry (0.0.0.0 gateway/DNS) remained visible because the Remove control was unavailable; the six named pools were configured and tested. Guest isolation was tested against selected endpoints, not every possible traffic flow.

## Security note

Before making this repository public, rotate the SSH credentials on all three devices, save the updated Packet Tracer file, and inspect it for embedded credentials or private keys. Do not publish reusable passwords or private keys.
