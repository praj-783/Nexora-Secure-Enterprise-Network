# 03 — Network Services

## Router-on-a-stick
R1 Gi0/0 is the trunk to SW1. Subinterfaces Gi0/0.10, .20, .30, .40, .50, and .99 use 802.1Q tags and own the matching .1 gateway addresses. The captured interface summary showed all six subinterfaces up/up.

## DHCP
Server0 (192.168.50.10/24) hosts named DHCP pools for the VLANs. R1 relays requests from VLANs 10, 20, 30, 40, and 99 using DHCP helper addresses. Client leases were confirmed in those five VLANs. Server0 is statically addressed in VLAN 50.

## DNS and HTTP
Server0 has DNS enabled with A record www.nexora.local → 192.168.50.10. HTTP is enabled and serves the Nexora intranet page. PC0 and Guest PC4 successfully opened http://www.nexora.local.

## Device management
SSHv2 is enabled on R1, SW1, and SW2. PC6 in VLAN 99 successfully authenticated to 192.168.99.1, .2, and .3. Management addresses are R1 .1, SW1 .2, and SW2 .3.

## Internet/WAN
No upstream Internet connection or NAT was configured; this project focuses on the internal enterprise network.
