# Enterprise Banking Network Infrastructure

A Cisco Packet Tracer lab that models a bank network: one head office with six
VLANs and three branch sites, each branch dual-homed to the head office over
two serial WAN links. The design covers VLAN segmentation, gateway redundancy,
multi-area OSPF with authentication, a redistributed EIGRP backup path, DHCP,
DNS and access control.

![Network topology](img/topology.png)

## Contents

| Path | Description |
| --- | --- |
| `bank-network-complete.pkt` | The Packet Tracer topology (saved with Packet Tracer 9.0.1) |
| `configs/` | Running configuration of each device, one file per device |
| `img/topology.png`, `img/topology.svg` | Topology diagram generated from the device configurations |
| `README.md` | This document |

## Design overview

| Site | Devices | LAN |
| --- | --- | --- |
| Head office (HQ) | `EG-R1`, `EG-R2` (routers), `HQ-SW1`, `HQ-SW2` (switches) | VLANs 10-60, 192.168.10.0/24 - 192.168.60.0/24 |
| London branch | `UK-R1`, `UK-SW1` | VLAN 100, 192.168.100.0/24 |
| Dubai branch | `DXB-R1`, `DXB-SW1` | VLAN 200, 192.168.200.0/24 |
| Qatar branch | `QTR-R1`, `QTR-SW1` | VLAN 250, 192.168.250.0/24 |

Five Cisco 2911 routers, five Catalyst 2960-24TT switches and 16 end devices
(14 PCs, one web server, one DNS server).

### Head office

- Two routers with 802.1Q subinterfaces (`Gi0/0.10` ... `Gi0/0.60`), one per
  VLAN, connected to `HQ-SW1` and `HQ-SW2` respectively (router-on-a-stick).
- `HQ-SW1` and `HQ-SW2` are joined by an LACP port-channel (`Gi0/1`-`Gi0/2`,
  mode active) that trunks all VLANs, so either router can reach every VLAN.
- HSRP provides a redundant default gateway per VLAN: the virtual address is
  `192.168.x.1`, shared by `EG-R1` (`192.168.x.2`) and `EG-R2` (`192.168.x.3`).
  `EG-R1` holds priority 110 and is active for VLANs 10, 20, 40, 50 and 60;
  `EG-R2` is active for VLAN 30.
- `EG-R1` runs the DHCP pools for the user VLANs (10, 20, 30, 40, 50) with
  `.1`-`.20` excluded, and hands out `192.168.60.11` as the DNS server.
- PVST+ with PortFast on the access ports facing end devices.

### Branch sites

Each branch has a router and a single flat LAN switch: one VLAN, one subnet,
a DHCP pool on the branch router, and no local HSRP (single router per site).
Every branch router is connected to **both** HQ routers:

- a **primary** serial link to `EG-R1` (OSPF, interface cost 10),
- a **backup** serial link to `EG-R2` (interface cost 100).

### Routing

- **OSPF 1** carries the HQ VLANs in area 0 and each branch in its own area:
  area 10 for London, area 20 for Dubai, area 30 for Qatar, covering the branch
  LAN and its WAN links. Router IDs are
  `1.1.1.1` (`EG-R1`) and `2.2.2.2` (`EG-R2`). Every serial interface uses
  MD5 message-digest authentication (key 1). `passive-interface default` keeps
  OSPF hellos off the LAN subinterfaces and off VLAN 60, so adjacencies form
  only on the serial links.
- **EIGRP 100** provides the backup path between `EG-R2` and `UK-R1` over the
  10.10.2.0/30 link. Both routers redistribute between OSPF and EIGRP
  (`redistribute ospf 1 metric 1544 2000 255 1 1500` and
  `redistribute eigrp 100 subnets`), so the London backup path is reachable
  from the OSPF domain. EIGRP is used only on that one link; OSPF remains the
  primary routing protocol everywhere else.

### Addressing

HQ VLANs:

| VLAN | Name | Subnet | Virtual gateway | DHCP pool |
| --- | --- | --- | --- | --- |
| 10 | OPERATIONS | 192.168.10.0/24 | 192.168.10.1 | `OPERATIONS` |
| 20 | FINANCE | 192.168.20.0/24 | 192.168.20.1 | `FINANCE` |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 | `HR` |
| 40 | IT | 192.168.40.0/24 | 192.168.40.1 | `IT` |
| 50 | CUSTOMER-SERVICE | 192.168.50.0/24 | 192.168.50.1 | `Customer_Service` |
| 60 | SERVERS | 192.168.60.0/24 | 192.168.60.1 | static |

Branch LANs:

| VLAN | Site | Subnet | Router address | DHCP pool |
| --- | --- | --- | --- | --- |
| 100 | London | 192.168.100.0/24 | 192.168.100.1 (`UK-R1`) | `LONDON-LAN` |
| 200 | Dubai | 192.168.200.0/24 | 192.168.200.1 (`DXB-R1`) | `DUBAI-LAN` |
| 250 | Qatar | 192.168.250.0/24 | 192.168.250.1 (`QTR-R1`) | `QATAR-LAN` |

WAN links (all /30, all with OSPF MD5 authentication):

| Subnet | HQ end | Branch end | Area | Cost | Role |
| --- | --- | --- | --- | --- | --- |
| 10.10.1.0/30 | `EG-R1` S0/1/0 - 10.10.1.1 | `UK-R1` S0/3/0 - 10.10.1.2 | 10 | 10 | primary |
| 10.10.2.0/30 | `EG-R2` S0/1/0 - 10.10.2.1 | `UK-R1` S0/3/1 - 10.10.2.2 | EIGRP 100 | 100 | backup |
| 10.10.3.0/30 | `EG-R1` S0/2/0 - 10.10.3.1 | `DXB-R1` S0/3/0 - 10.10.3.2 | 20 | 10 | primary |
| 10.10.4.0/30 | `EG-R2` S0/2/0 - 10.10.4.1 | `DXB-R1` S0/3/1 - 10.10.4.2 | 20 | 100 | backup |
| 10.10.5.0/30 | `EG-R1` S0/3/0 - 10.10.5.1 | `QTR-R1` S0/3/0 - 10.10.5.2 | 30 | 10 | primary |
| 10.10.6.0/30 | `EG-R2` S0/3/0 - 10.10.6.1 | `QTR-R1` S0/3/1 - 10.10.6.2 | 30 | 100 | backup |

Servers and management addresses:

| Device | Address | Role |
| --- | --- | --- |
| `APP` | 192.168.60.10 | HTTP/HTTPS server, published as `bank.local` and `www.bank.local` |
| `DB` | 192.168.60.11 | DNS server (A records for `bank.local` and `www.bank.local`) |
| `HQ-SW1` | 192.168.40.11 (Vlan40) | switch management, gateway 192.168.40.1 |
| `HQ-SW2` | 192.168.40.12 (Vlan40) | switch management, gateway 192.168.40.1 |
| `UK-SW1` | 192.168.100.2 (Vlan100) | switch management, gateway 192.168.100.1 |
| `DXB-SW1` | 192.168.200.2 (Vlan200) | switch management, gateway 192.168.200.1 |
| `QTR-SW1` | 192.168.250.2 (Vlan250) | switch management, gateway 192.168.250.1 |

## What is configured

- VLAN segmentation with 802.1Q trunking at the head office and one flat
  access VLAN per branch.
- LACP port-channel between the two HQ switches carrying VLANs 10-60.
- HSRP gateway redundancy on all six HQ VLANs, with preemption and priorities.
- Multi-area OSPF with MD5 authentication on every WAN link, and passive
  interfaces on all LAN-facing interfaces.
- EIGRP 100 as the backup path between `EG-R2` and London, with mutual
  redistribution between OSPF and EIGRP.
- DHCP pools per VLAN with excluded static ranges and an internal DNS server
  option; static addressing for servers and switch management interfaces.
- Extended ACL `USERS-IN` inbound on the HQ user VLAN subinterfaces: DHCP, DNS,
  HTTP/HTTPS to the servers, ICMP echo to the gateways and server subnet, and
  access to the IT management subnet are permitted; other internal-to-internal
  traffic is denied and internet-bound traffic is permitted.
- Extended ACL `WAN-IN` inbound on every active serial interface: multicast,
  the 10.10.0.0/16 transit space, the same service flows to the servers, and
  the three branch switch management addresses towards the IT subnet.
- Standard ACL `MGMT-ONLY` inbound on every switch management SVI, permitting
  only 192.168.40.0/24 (the IT VLAN).
- SSH configured for device management, local privilege-15 user, `login local`
  on the vty lines, `service password-encryption`, and SSH version 2.
- PVST+ spanning tree with PortFast on access ports.

## How to run

1. Install Cisco Packet Tracer 9.0.1 or later (the file was saved by 9.0.1).
2. Open `bank-network-complete.pkt`.
3. Wait for STP and OSPF convergence; the serial links come up immediately and
   the HSRP groups settle once both HQ routers are up.
4. Open a PC in a user VLAN, set it to DHCP, and check the address it receives.

Things worth checking in the running lab:

- A PC in VLAN 10, 20, 30 or 50 receives an address from its own pool with
  `192.168.60.11` as DNS, and can ping its default gateway.
- `http://www.bank.local` resolves through the DNS server and loads from
  `192.168.60.10`.
- Traffic between two user VLANs is blocked by `USERS-IN`, while traffic to the
  server VLAN on the permitted ports is allowed.
- Shutting the primary serial interface on a branch router moves its traffic to
  the backup link through `EG-R2` (OSPF cost 100, or EIGRP for London).
- Switch management addresses answer only from the IT VLAN.

## Verification

The design was **verified by configuration review**: the address plan, VLAN and
trunk assignments, HSRP group configuration, OSPF areas and authentication,
redistribution, DHCP scopes and exclusions, and management addressing were
checked against each other device by device, and the ACLs were evaluated rule
by rule against the traffic flows the design is meant to permit and deny.

The topology has **not** been run end to end in Packet Tracer for this
publication, so no convergence, failover or throughput results are claimed.
The checklist above is what to look at when you open the file.

## Notes

- **Credentials.** The text configs in `configs/` have the enable secret, the
  local user secret and the OSPF MD5 key replaced with the placeholders
  `<LAB-PASSWORD>` and `<LAB-OSPF-KEY>`. The saved topology file still contains
  the simple test credentials it was built with. They exist so the lab can be
  opened and poked at locally; treat them as lab-only and change them before
  using any of this configuration anywhere real.
- **VLAN 30.** `EG-R1` is configured with priority 10 on the VLAN 30 HSRP group,
  so `EG-R2` is the active gateway for HR and `EG-R1` is the standby.
- **OSPF adjacencies.** Both HQ routers keep their LAN subinterfaces passive,
  so no OSPF adjacency forms between `EG-R1` and `EG-R2` across the HQ VLANs;
  each router peers with the branch routers over its own serial links.
- **Scope.** The network is internal only: no NAT, no default route to an
  outside network, and no firewall device.
