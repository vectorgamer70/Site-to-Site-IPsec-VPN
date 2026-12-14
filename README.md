# Site-to-Site IPsec VPN Lab

## Project Overview

This project demonstrates a redundant, multi-site enterprise network connected across two simulated ISP networks. The two sites use routed campus networks, VLAN segmentation, first-hop redundancy, OSPF, eBGP, and policy-based site-to-site IPsec VPN tunnels.

The lab was built in Cisco Modeling Labs (CML) to practice enterprise routing, switching, network security, WAN connectivity, and troubleshooting.

## Topology

![Site-to-site VPN topology](diagrams/site-to-site-vpn-topology.JPG)

The design includes:

- Two enterprise sites, each with two edge routers.
- Two ISP routers providing separate WAN paths between the sites.
- Two Layer 3 core/distribution switches and two Layer 2 access switches at each site.
- Separate workstation, server, and management VLANs.
- Redundant default gateways using HSRP.
- OSPF between each site's edge routers and core switches.
- eBGP between the two ISP routers.
- Two separate IPsec VPN tunnels between the sites.

## Device Inventory

| Device group | Site 1 | Site 2 |
|---|---|---|
| Edge routers | Site1R1, Site1R2 | Site2R1, Site2R2 |
| Core/distribution switches | Site1Sw1, Site1Sw2 | Site2Sw1, Site2Sw2 |
| Access switches | Site1AL1, Site1AL2 | Site2AL1, Site2AL2 |

The WAN contains `ISP1` and `ISP2`.

## VLANs and IP Addressing

| VLAN | Purpose | Site 1 subnet | Site 2 subnet |
|---:|---|---|---|
| 10 | Workstations | `10.1.10.0/24` | `10.2.10.0/24` |
| 20 | Servers | `10.1.20.0/24` | `10.2.20.0/24` |
| 99 | Network management | `10.1.99.0/24` | `10.2.99.0/24` |

VLANs 10 and 20 are used for endpoint networks. VLAN 99 provides switch management and is configured as the native VLAN on the relevant 802.1Q trunks.

The core switches also use routed transit VLANs to connect to the edge routers. These are local routed links, not endpoint VLANs that need to be carried throughout the access-layer trunk topology.

| Site | Transit VLAN | Core SVI | Router address |
|---|---:|---|---|
| Site 1 | 5 | `10.1.5.2/30` on Site1Sw1 | `10.1.5.1/30` on Site1R1 |
| Site 1 | 6 | `10.1.6.2/30` on Site1Sw2 | `10.1.6.1/30` on Site1R2 |
| Site 2 | 5 | `10.2.5.2/30` on Site2Sw1 | `10.2.5.1/30` on Site2R1 |
| Site 2 | 6 | `10.2.6.2/30` on Site2Sw2 | `10.2.6.1/30` on Site2R2 |

### Default Gateways

HSRP provides redundant default gateways for the endpoint and management VLANs.

| Site | VLAN | HSRP virtual IP |
|---|---:|---|
| Site 1 | 10 | `10.1.10.1` |
| Site 1 | 20 | `10.1.20.1` |
| Site 1 | 99 | `10.1.99.1` |
| Site 2 | 10 | `10.2.10.1` |
| Site 2 | 20 | `10.2.20.1` |
| Site 2 | 99 | `10.2.99.1` |

HSRP active-gateway responsibilities are split between the two core switches. IP SLA tracking is configured to influence HSRP priority when the configured remote reachability probe fails.

## Switching and Campus Routing

The core/distribution switches provide Layer 3 SVIs for VLANs 10, 20, and 99. OSPF process 1, area 0, provides routing between the core switches and the edge routers over the routed transit links.

The access switches operate at Layer 2. Endpoint access ports are assigned to the appropriate workstation or server VLAN, and uplinks use 802.1Q trunks. Rapid PVST is enabled, with spanning-tree root priorities configured on the core switches.

DHCP relay is configured on the VLAN 10 and VLAN 20 gateway interfaces to forward client requests to the site edge routers, which provide the DHCP scopes. The transit VLANs are used for routed connectivity between the core switches and routers; they do not need to be extended across access-layer trunks for DHCP relay to function.

## WAN Routing

The two ISP routers exchange routes using eBGP:

| ISP | BGP autonomous system | Loopback |
|---|---:|---|
| ISP1 | 65001 | `8.8.8.8/32` |
| ISP2 | 65002 | `9.9.9.9/32` |

The ISP-to-ISP eBGP peering uses `7.7.7.0/30`:

- ISP1: `7.7.7.1/30`
- ISP2: `7.7.7.2/30`

Each ISP provides WAN connectivity to one edge router at each site. The edge routers use static default routes toward their directly connected ISP routers.

## Site-to-Site IPsec VPN

The lab uses two separate policy-based IPsec VPN tunnels:

| Tunnel | Site 1 peer | Site 2 peer | Path |
|---|---|---|---|
| Primary | Site1R1 `1.1.1.2` | Site2R1 `2.2.2.2` | ISP1 |
| Secondary | Site1R2 `3.3.3.2` | Site2R2 `4.4.4.2` | ISP2 |

The VPN configuration uses:

- IKEv1 / ISAKMP.
- Pre-shared-key authentication.
- AES-256 encryption and SHA-512 integrity for IKE.
- Diffie-Hellman group 16 for IKE key exchange.
- ESP AES-256 encryption with SHA-512 HMAC for IPsec.
- Tunnel mode and Perfect Forward Secrecy (PFS) group 14.
- Crypto ACL 100 to identify interesting traffic.
- Crypto maps applied to the WAN-facing interfaces.

The crypto ACLs define the traffic permitted to use the VPN. The two tunnels are configured independently. Actual path selection and failover behavior should be described based on the results of the lab's failover tests rather than assumed from the presence of two tunnels.

## Security Features

The lab includes the following security controls:

- Inbound access control lists on the WAN-facing interfaces.
- Explicit WAN ACL permits for VPN negotiation and encapsulated traffic.
- SSH access for device management, with VTY access restricted by standard ACLs.
- Local authentication and `aaa new-model`.
- HTTP and HTTPS management services disabled.
- VLAN separation between workstations, servers, and network management.

## Configuration Files

Device configurations are organized by site and device role:

```text
configs/
├── site1/
│   ├── routers/
│   └── switches/
├── site2/
│   ├── routers/
│   └── switches/
└── wan/
```

The topology image is stored in `diagrams/`.

## Verification and Troubleshooting

Verification evidence and test outcomes are maintained in `verification/test-results.txt`.

Useful commands for validating the lab include:

```text
show ip bgp summary
show ip ospf neighbor
show standby brief
show ip route
show crypto isakmp sa
show crypto ipsec sa
show access-lists
```

A key troubleshooting lesson from this lab was that successful IKE/IPsec negotiation does not, by itself, prove end-to-end application connectivity. The WAN interface ACLs must also permit the required VPN traffic, including the relevant decrypted traffic. During troubleshooting, the outside ACL was found to be blocking traffic even though IPsec security associations and encapsulation/decapsulation counters indicated that the VPN was active.

## Lab Scope

This is a hands-on learning and demonstration lab. Configuration details and test results reflect the simulated environment and should not be treated as a production deployment template without further design review, security hardening, and validation.
