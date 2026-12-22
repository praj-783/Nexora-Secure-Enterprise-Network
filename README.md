# Nexora Technologies — Secure Enterprise Network

A hands-on Cisco Packet Tracer enterprise LAN project focused on network segmentation, inter-VLAN routing, essential network services, secure device administration, and guest access control.

This project was built as a learning exercise to design, configure, test, and document a small enterprise-style network. It demonstrates the practical application of VLANs, 802.1Q trunking, router-on-a-stick, DHCP, DNS, SSH, switch port security, and extended ACLs.

## Actual Cisco Packet Tracer implementation

The screenshot below shows the Packet Tracer workspace used during the implementation. It provides a view of the device layout and physical/logical cabling in the simulation.

![Actual Cisco Packet Tracer workspace — Nexora enterprise network](screenshots/01-packet-tracer-workspace.png)

*Figure 1. Cisco Packet Tracer workspace.*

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

- **VLAN segmentation:** Six VLANs separate administrative, IT, employee, guest, server, and management traffic.
- **Trunking and routing:** 802.1Q trunk links and router-on-a-stick provide inter-VLAN connectivity.
- **DHCP:** Server0 provides DHCP pools, with DHCP relay configured on the router for client VLANs.
- **DNS and HTTP:** The `www.nexora.local` record resolves to the internal server, which hosts a Nexora intranet page.
- **Secure administration:** SSHv2 is configured for remote management of the router and both switches.
- **Switch port security:** Sticky MAC learning, a one-MAC limit, and `restrict` violation mode are configured on selected access ports.
- **Guest access control:** An extended ACL permits DHCP, DNS, and HTTP access to Server0 while denying guest access to selected internal networks.

## Validation highlights

- All six router subinterfaces were verified up/up.
- DHCP leases were confirmed in VLANs 10, 20, 30, 40, and 99; Server0 is statically addressed in VLAN 50.
- SSH access from the management VLAN was tested successfully against R1, SW1, and SW2.
- Port-security tables showed four sticky MAC entries on SW1 and five on SW2, with zero violations at capture time.
- Guest PC4 was blocked from the tested Admin and IT endpoints and successfully opened the permitted internal website.
- Admin PC0 successfully pinged IT PC1 (4/4 replies, 0% loss).

These are selected lab validation results, not a claim of exhaustive security testing.

## Project structure

```text
Nexora-Secure-Enterprise-Network/
├── README.md
├── LICENSE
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

## Documentation and evidence

The [screenshots folder](screenshots/) contains implementation and verification evidence in a numbered sequence. The [documentation folder](documentation/) contains the detailed architecture, addressing, services, security, and testing notes.

## Scope and limitations

This is an internal Packet Tracer lab simulation, not a production deployment. No Internet/WAN connectivity or NAT is configured. Packet Tracer's default `serverPool` entry (0.0.0.0 gateway/DNS) remained visible because the Remove control was unavailable; the six named pools were configured and tested. Guest isolation was tested against selected endpoints, not every possible traffic flow.

## Security note

This repository is intended for learning and demonstration. Any credentials configured in the Packet Tracer lab must be treated as public demo credentials once the repository is public: do not reuse them on real devices or accounts. Do not add real passwords, API tokens, private keys, or personal data to the repository or its commit history.

## License

Released under the [MIT License](LICENSE).
