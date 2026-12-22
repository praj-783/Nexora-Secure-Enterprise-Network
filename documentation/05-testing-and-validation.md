# 05 — Testing and Validation

| Area | Test / observation | Result |
|---|---|---|
| VLANs | show vlan brief on both switches | Six VLANs active; access-port mapping confirmed |
| Router gateways | show ip interface brief on R1 | Six subinterfaces up/up |
| DHCP | Client lease checks in VLANs 10, 20, 30, 40, 99 | Expected subnet, gateway, and DNS received |
| Server | Server0 pinged 192.168.50.1 | 4/4 replies |
| Inter-VLAN | PC0 pinged PC1 at 192.168.20.100 | 4/4 replies, 0% loss |
| Same VLAN across switches | PC2 pinged PC7 in VLAN 30 | 4/4 replies, 0% loss |
| SSH | PC6 connected to R1, SW1, SW2 | Successful sessions |
| Port security | SW1/SW2 secure MAC tables | Four/five SecureSticky entries; max 1 per port; zero violations at capture |
| Guest isolation | PC4 pinged tested Admin and IT endpoints | Destination host unreachable |
| Guest approved service | PC4 opened http://www.nexora.local | Website loaded |
| Configuration persistence | copy running-config startup-config on all devices | [OK] confirmed |

## Limitations
Initial pings to some newly contacted devices timed out while ARP resolved; subsequent packets succeeded. Guest isolation was tested against selected endpoints, not every possible flow. DHCP leases were checked in VLANs 10, 20, 30, 40, and 99; Server0 is static in VLAN 50. The default Packet Tracer serverPool remained because the Remove control was unavailable. No Internet/WAN/NAT test exists because no Internet edge was configured.
