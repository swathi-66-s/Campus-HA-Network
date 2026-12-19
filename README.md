<<<<<<< HEAD
# CampusLink-HA

**A resilient, multi-site college network designed and tested in Cisco Packet Tracer (CCNA Domains 1 to 4).**

CampusLink-HA connects a Main Campus and two satellite campuses (Campus A and Campus B) through redundant routers, with an ISP at the edge. It was built in stages and tested at each stage, including a failover test that proves traffic keeps flowing when a gateway router fails.

![Final topology](screenshots/01-topology-final.png)

> Serial cables are always drawn red in Packet Tracer. All other links show green (up).

## Highlights
- 3 sites connected in a ring plus an ISP, so there is more than one path between sites
- VLSM addressing plan (/24, /25, /26, /27, /28, /30, /32)
- Redundant gateways with HSRP, with load sharing between R1 and R2
- Planned spanning tree roots with Rapid-PVST, and EtherChannel (LACP) between distribution switches
- OSPF routing with a default route to the ISP
- Central DHCP with relay, DNS, static and dynamic NAT, NTP and syslog
- Failover tested: R1 shut down, traffic continued through R2

## Devices
| Role | Devices | Model |
|---|---|---|
| Routers | R1, R2 (Main), RA (Campus A), RB (Campus B), ISP | Cisco 2911 (HWIC-2T serial module on R1, R2, RA, RB) |
| Distribution switches | DS1, DS2 | Cisco 3560-24PS |
| Access switches | AS1 (Main), SA (Campus A), SB (Campus B) | Cisco 2960-24TT |
| Servers | SRV1 (DHCP, DNS, NTP, syslog), WebServer (ISP side) | Server-PT |
| Hosts | PC-M1, PC-M2, PC-A1, PC-A2, PC-B1, PC-B2 | PC-PT |
| Access points | AP-A, AP-B | AccessPoint-PT (placed and cabled, SSIDs not configured) |

## Addressing plan
| Site | VLAN | Name | Subnet | Gateway |
|---|---|---|---|---|
| Main | 10 | Staff | 10.1.10.0/24 | 10.1.10.1 (HSRP) |
| Main | 20 | Students | 10.1.20.0/24 | 10.1.20.1 (HSRP) |
| Main | 30 | Servers | 10.1.30.0/26 | 10.1.30.1 (HSRP) |
| Main | 99 | Management | 10.1.99.0/27 | 10.1.99.1 (HSRP) |
| Campus A | 10 / 20 / 99 | Staff / Students / Mgmt | 10.2.10.0/25, 10.2.20.0/25, 10.2.99.0/28 | .1 on each |
| Campus B | 10 / 20 / 99 | Staff / Students / Mgmt | 10.3.10.0/25, 10.3.20.0/25, 10.3.99.0/28 | .1 on each |

| Link | Subnet |
|---|---|
| R1 to R2 | 10.0.0.0/30 |
| R1 to RA (serial) | 10.0.0.4/30 |
| R2 to RB (serial) | 10.0.0.8/30 |
| RA to RB | 10.0.0.12/30 |
| R1 to ISP | 203.0.113.0/30 |
| R2 to ISP | 203.0.113.4/30 |
| ISP to web server | 198.51.100.0/24 |
| Loopbacks (OSPF router IDs) | 10.255.0.1 to 10.255.0.4 (/32) |

## What was configured, by CCNA domain
**Domain 1, Network Fundamentals:** VLSM plan, cabling (straight-through, cross-over, serial DCE), loopbacks, interface verification

**Domain 2, Network Access:** VLANs, 802.1Q trunks, EtherChannel (LACP), Rapid-PVST with split root bridges, PortFast, management SVIs

**Domain 3, IP Connectivity:** router-on-a-stick inter-VLAN routing, HSRP with load sharing and preempt, OSPFv2 (area 0, passive interfaces, default-information originate), static default routes

**Domain 4, IP Services:** DHCP server with six pools, DHCP relay, DNS, static and dynamic NAT, NTP, syslog

## Design decisions
- **Split spanning tree roots:** DS1 is root for VLANs 10 and 30, DS2 for VLANs 20 and 99. Traffic is shared between both distribution switches, and each is the backup for the other.
- **HSRP priorities match the roots:** R1 is Active for VLANs 10 and 30, R2 for VLANs 20 and 99, so the gateway and the root bridge for each VLAN are on the same side.
- **/30 links:** router-to-router links only need two addresses, so a /30 avoids wasting space.
- **Passive interfaces in OSPF:** hellos are only sent on router-to-router links, not to user VLANs.
- **Dynamic NAT with pools (no PAT):** each host gets its own public address from a pool, and SRV1 has a static public address (203.0.113.30). The ISP routes the public pools back to each router.

## Key configuration snippets
**DS1 (spanning tree and EtherChannel)**
```
spanning-tree mode rapid-pvst
spanning-tree vlan 10,30 root primary
spanning-tree vlan 20,99 root secondary
interface range f0/23-24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
```
**R1 (HSRP, OSPF, NAT)**
```
interface g0/0.10
 encapsulation dot1q 10
 ip address 10.1.10.2 255.255.255.0
 standby 10 ip 10.1.10.1
 standby 10 priority 110
 standby 10 preempt
 ip helper-address 10.1.30.10
router ospf 1
 router-id 10.255.0.1
 passive-interface default
 no passive-interface g0/1
 no passive-interface s0/0/0
 default-information originate
ip nat pool R1POOL 203.0.113.17 203.0.113.26 netmask 255.255.255.240
ip nat inside source list 1 pool R1POOL
ip nat inside source static 10.1.30.10 203.0.113.30
```

## Verification and test results
| Test | Result | Screenshot |
|---|---|---|
| Router interfaces and directly connected pings | All up/up, 100% success | [04](screenshots/04-R1-interfaces-and-pings.png) |
| VLANs and trunks | VLANs 10, 20, 30, 99 active, trunks up | [05](screenshots/05-DS1-vlans-and-trunks.png) |
| EtherChannel | Po1(SU) with Fa0/23 and Fa0/24 bundled | [06](screenshots/06-DS2-etherchannel-and-trunks.png) |
| Root bridges | DS1 root for VLAN 10, DS2 root for VLAN 20 | [07](screenshots/07-DS1-spanning-tree-root-vlan10.png), [08](screenshots/08-DS2-spanning-tree-root-vlan20.png) |
| Inter-VLAN routing | PCs reach gateway, other VLANs and SRV1 | [10](screenshots/10-PC-M1-inter-vlan-pings.png) |
| HSRP and OSPF | R1 Active for 10 and 30, OSPF neighbors FULL | [11](screenshots/11-R1-hsrp-and-ospf-neighbors.png) |
| OSPF routes | RA learns all sites and the default route | [12](screenshots/12-RA-routing-table.png) |
| Cross-site connectivity | Main reaches Campus A and Campus B | [13](screenshots/13-PC-M1-cross-site-pings.png) |
| DHCP, DNS | Six pools, names resolve | [16](screenshots/16-dhcp-pools.png), [17](screenshots/17-dns-ping-by-name.png) |
| NAT | Pool in use, no misses | [18](screenshots/18-nat-statistics.png) |
| NTP and syslog | Clock synchronized, logs received on SRV1 | [19](screenshots/19-ntp-synchronized.png), [20](screenshots/20-syslog-server.png) |

## Failover test
| Step | Action | Observed result |
|---|---|---|
| 1 | Started a continuous ping from PC-M1 to a Campus A PC | Replies received |
| 2 | Shut down R1 g0/0 (the Active router for VLANs 10 and 30) | R2 became Active for all four HSRP groups |
| 3 | Watched the ping | Replies continued with no loss |
| 4 | Re-enabled R1 g0/0 | R1 took back groups 10 and 30 (preempt) |

Screenshots: [continuous ping](screenshots/14-failover-continuous-ping.png), [R2 Active](screenshots/15-failover-R2-active.png)

## Not included
PAT (overload), SNMP, QoS and wireless SSID configuration, IPv6.

## How to open the lab
Open `CampusLink-HA.pkt` in Cisco Packet Tracer 8.x. Device configurations are saved in each device.

## Repository structure
```
CampusLink-HA/
  README.md
  CampusLink-HA.pkt
  screenshots/
```

## Skills demonstrated
IPv4, VLSM, VLANs, 802.1Q trunking, EtherChannel (LACP), Rapid-PVST, inter-VLAN routing, HSRP, OSPF, DHCP and relay, DNS, static and dynamic NAT, NTP, syslog, Cisco IOS troubleshooting
=======
# campuslink-ha-network
>>>>>>> ce52467bcccbaddeeec3bdb2f3340883b64da959
