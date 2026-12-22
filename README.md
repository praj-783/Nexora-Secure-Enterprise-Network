# Nexora Technologies — Secure Enterprise Network

A Cisco Packet Tracer enterprise LAN simulation demonstrating six department-based VLANs, router-on-a-stick inter-VLAN routing, DHCP, DNS, HTTP, SSHv2, switch port security, and a guest access-control policy.

## Architecture

The topology uses a Cisco 2911 router, two Cisco 2960-24TT switches, eight PCs, and one Server-PT. R1 connects to SW1 over an 802.1Q trunk; SW1 connects to SW2 over a second trunk. Six router subinterfaces provide the VLAN gateways.

## VLAN plan

| VLAN | Name | Network | Gateway | Endpoints |
|---:|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | PC0, SW1 Fa0/1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | PC1, SW1 Fa0/2 |
| 30 | EMPLOYEES | 192.168.30.0/24 | 192.168.30.1 | PC2/PC3 on SW1; PC7 on SW2 |
| 40 | GUEST | 192.168.40.0/24 | 192.168.40.1 | PC4/PC5, SW2 |
| 50 | SERVERS | 192.168.50.0/24 | 192.168.50.1 | Server0, SW2 Fa0/5 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | PC6, SW2 Fa0/3 |

Server0 is statically addressed at 192.168.50.10. Switch management addresses are SW1 192.168.99.2 and SW2 192.168.99.3.

## Implemented features

- Six VLANs and 802.1Q trunks.
- Router-on-a-stick inter-VLAN routing.
- DHCP pools on Server0 and DHCP relay on client VLANs.
- DNS record www.nexora.local and HTTP intranet page.
- SSHv2 remote management of R1, SW1, and SW2.
- Sticky MAC port security, one MAC per access port, restrict mode.
- Guest ACL permitting DHCP, DNS and HTTP to Server0 while denying access to internal VLANs.

## Validation highlights

- Six router subinterfaces observed up/up.
- DHCP leases confirmed in VLANs 10, 20, 30, 40, and 99.
- PC6 successfully connected to all three network devices using SSH.
- Port-security tables showed four sticky MAC entries on SW1 and five on SW2; zero violations at capture time.
- Guest PC4 was blocked from tested Admin and IT endpoints and successfully opened the internal website.
- Admin PC0 pinged IT PC1 successfully (4/4 replies, 0% loss).

## Documentation

See the documentation folder for architecture, addressing, services, security, and test results. Diagrams and screenshots are organized in their respective folders.

## Scope and caveats

This is an internal Packet Tracer lab, not a production deployment. No Internet/WAN or NAT is configured. Packet Tracer's default serverPool entry (0.0.0.0 gateway/DNS) remained visible because the Remove control was unavailable; six named pools were configured and tested. Guest isolation was tested against selected endpoints, not every possible flow.

**Before making this repository public:** rotate the SSH credentials on all three devices, save the updated Packet Tracer file, and inspect the file for embedded credentials/private keys. Never publish reusable passwords or private keys.
