# 02 — VLAN and IP Addressing

All VLANs use /24 subnets (255.255.255.0). The router subinterface address is each VLAN's default gateway.

| VLAN | Name | Subnet | Gateway | Access assignment |
|---:|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | SW1 Fa0/1 → PC0 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | SW1 Fa0/2 → PC1 |
| 30 | EMPLOYEES | 192.168.30.0/24 | 192.168.30.1 | SW1 Fa0/3–4 → PC2/PC3; SW2 Fa0/4 → PC7 |
| 40 | GUEST | 192.168.40.0/24 | 192.168.40.1 | SW2 Fa0/1–2 → PC4/PC5 |
| 50 | SERVERS | 192.168.50.0/24 | 192.168.50.1 | SW2 Fa0/5 → Server0 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | SW2 Fa0/3 → PC6 |

## Infrastructure addresses
- Server0: 192.168.50.10/24, gateway 192.168.50.1, DNS 192.168.50.10.
- SW1 VLAN 99 SVI: 192.168.99.2/24.
- SW2 VLAN 99 SVI: 192.168.99.3/24.

## DHCP
Server0 has named pools for all six VLANs; client ranges start at .100. Limits are 50 for ADMIN/IT, 100 for EMPLOYEES/GUEST, and 30 for SERVERS/MANAGEMENT. R1 relays requests on VLAN subinterfaces 10, 20, 30, 40, and 99 to 192.168.50.10. Server0 is static in VLAN 50.

**Observed caveat:** Packet Tracer also showed its default serverPool with gateway and DNS 0.0.0.0. The Remove control was unavailable, so it remained. Six named pools and client leases were tested.
