# Enterprise Network Design — Campus + Branch with Site-to-Site VPN

A Cisco Packet Tracer implementation of a CCNA-level enterprise network connecting a main campus to a remote branch via a site-to-site IPsec VPN. Built as the final project for the Computer Networks course at Misr International University.

The design covers Layer 2 segmentation (VLANs + 802.1Q trunking + EtherChannel), Layer 3 routing across two different protocols with mutual redistribution (OSPF + EIGRP), end-user services (DHCP, DNS, NTP, syslog), Internet edge (NAT/PAT), and inter-site security (IPsec VPN).

## Topology Overview

- **Main campus:** multi-VLAN network with Layer 3 switching, redundant core, EtherChannel-bonded uplinks
- **Branch site:** smaller network connected to campus over an emulated WAN
- **WAN edge:** dual-protocol routing with OSPF/EIGRP redistribution
- **Security:** site-to-site IPsec VPN tunnel between campus and branch edge routers
- **Services:** centralized DHCP, DNS, web, email, NTP, and syslog servers

## Protocols & Features Implemented

| Layer | Implementation |
|---|---|
| **L2** | VLANs, 802.1Q trunking, EtherChannel (LACP), Spanning Tree |
| **L3 — Routing** | OSPF (single area), EIGRP (separate AS), mutual route redistribution |
| **L3 — Addressing** | VLSM subnetting across 12+ subnets |
| **L3 — Services** | DHCP server + IP helper-address relay |
| **NAT** | Dynamic NAT with PAT (overload), Static NAT for inbound services |
| **VPN** | ISAKMP Phase 1, IPsec Phase 2, transform-sets, pre-shared key authentication |
| **Services** | DNS, web (HTTP/HTTPS), email (SMTP/POP3), NTP, syslog, wireless |

## Files

- `topology/CN_FINAL_PROJECT.pka` — full Packet Tracer file
- `docs/CN_FINAL_PROJECT.docx` — design report, IP plan, protocol configs
- `presentation/Computer_Networks_Project.pptx` — defense slides

## How to Open

Open `topology/CN_FINAL_PROJECT.pka` in Cisco Packet Tracer 8.x or later.

To verify the design end-to-end:
1. Test L2 with `show interfaces trunk` and `show etherchannel summary` on switches
2. Test routing with `show ip route` on edge routers (confirm OSPF + EIGRP routes redistributed)
3. Test DHCP by releasing/renewing on an end host
4. Test VPN with `show crypto isakmp sa` and `show crypto ipsec sa` on edge routers; ping across the tunnel
5. Test NAT with `show ip nat translations` after generating outbound traffic

## Skills Demonstrated

- Hierarchical network design (access / distribution / core)
- VLSM subnetting and IP address planning
- Routing protocol selection and redistribution
- Edge security and IPsec VPN configuration
- Network services configuration and troubleshooting

## Team

Academic team project. Built at Misr International University, Computer Networks course.

## License

MIT — academic use.
