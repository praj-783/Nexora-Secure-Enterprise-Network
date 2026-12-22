# 04 — Security Implementation

## SSH remote administration
SSHv2 is enabled on Nexora-R1, Nexora-SW1, and Nexora-SW2. Local user authentication is configured on VTY lines, with SSH as the permitted remote transport. PC6 successfully established sessions to all three management addresses.

## Switch port security
Sticky MAC learning is enabled on SW1 Fa0/1–Fa0/4 and SW2 Fa0/1–Fa0/5. Each port allows one secure MAC address. Violation mode is restrict, which drops violating traffic and records/counts the event without shutting down the port. Evidence showed four sticky entries on SW1 and five on SW2, with zero violations at capture time.

## Guest access-control list
Extended ACL GUEST_RESTRICTION is applied inbound on R1 Gi0/0.40. It permits DHCP client traffic, DNS to Server0 (UDP/TCP 53), and HTTP to Server0 (TCP 80). It then denies Guest-subnet traffic to internal VLANs 10, 20, 30, 50, and 99, followed by a deny for other destinations.

Guest PC4 (192.168.40.100) opened the approved intranet website and received destination-unreachable responses when pinging tested Admin and IT hosts. This demonstrates selected policy behavior, not an exhaustive security assessment.

## Credential hygiene
Initial lab credentials were exposed during development. Rotate credentials on all three devices before public release, save the updated Packet Tracer file, and inspect it for embedded secrets. Never publish passwords or private keys.
