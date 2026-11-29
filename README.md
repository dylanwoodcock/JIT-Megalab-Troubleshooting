# JIT-Megalab-Troubleshooting
Problems I solved while working this final test of networking fundamentals.

# CCNA Megalab: Troubleshooting Log

A two-site enterprise network built in Cisco Packet Tracer as the capstone lab from [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) CCNA course. The topology and task list come from the course. The configuration, verification and troubleshooting below are my own work.

This write-up covers the problems I hit while building the network, how I tracked each one down, and what I learned. The lab files and instructions belong to Jeremy's IT Lab and aren't included here.

## What I built

Two offices (Office A and Office B) with a three-tier design: access switches, distribution switches, a core switch pair (CSW1/CSW2) and an edge router (R1) with two ISP links.

| Area | Technologies |
|---|---|
| Layer 2 | VLANs, 802.1Q trunks, VTP v2 (server/client), Rapid PVST+, DTP disabled |
| Link aggregation | EtherChannel: PAgP and LACP, Layer 2 and Layer 3 (routed) port-channels |
| Gateway redundancy | HSRPv2 on the distribution switches |
| Routing | OSPF (point-to-point links, passive loopbacks, default-route origination), primary and floating static default routes |
| Services | DHCP server on R1 with relay (`ip helper-address`), DHCP option 43 for WLC discovery, DNS, NTP with authentication |
| Edge | NAT/PAT |
| Management and security | SSH only with VTY ACLs, SNMP, syslog, IOS image transfer over FTP |
| Wireless | Lightweight APs joined to a WLC |

## Troubleshooting log

Each problem follows the same format: what I saw, how I narrowed it down, the cause and the fix.

### 1. OSPF default route not reaching the core and distribution switches

- **Symptom:** I configured `default-information originate` on R1, but the Layer 3 switches never installed a default route.
- **Investigation:** I worked through it one layer at a time:
  1. `show ip route` on R1: R1 had its own default route, so it had a route to advertise.
  2. `show ip ospf neighbor`: adjacencies to CSW1 and CSW2 were FULL.
  3. `show ip ospf database external` on R1: the Type 5 LSA for 0.0.0.0/0 was being originated.
  4. `show ip ospf neighbor` on CSW1 showed DR/BDR roles on the R1 link. That meant the link was still using the default broadcast network type.
- **Root cause:** The R1–CSW1 and R1–CSW2 links were missing `ip ospf network point-to-point`.
- **Fix:** I set point-to-point on both ends of each R1–core link. The default route then showed up on the downstream switches.
- **Lesson:** Check each layer in order: does the route exist, are neighbors up, is the LSA there, is it installed? Stop at the first step that fails. A DR/BDR election on a link that should be point-to-point is a quick sign that the network type is wrong.

### 2. Static default route pointing at a network address

- **Symptom:** Return traffic from the internet side was broken even though R1 showed an active default route (`S* 0.0.0.0/0 [1/0]`).
- **Investigation:** I read through `show ip route` and saw that the next hop was `203.0.113.0`. That's the network ID of the ISP subnet, not a real router.
- **Root cause:** A typo in the static route: the next hop was the network address instead of the ISP gateway.
- **Fix:** I pointed the route at the correct ISP next-hop address.
- **Lesson:** A route can show as active in the routing table and still be wrong. Always check the next hop, not just that the route is there.

### 3. DHCP relay configured on the wrong interface

- **Symptom:** Clients in the user VLANs weren't getting addresses from R1.
- **Root cause:** I had put `ip helper-address` on the interface facing R1 (the DHCP server) and had tried to add it to a physical Layer 2 port.
- **Fix:** I moved the helper address to the client-facing SVIs (`interface vlan 10`, `vlan 20` and so on) on each distribution switch, pointing at R1's loopback. The loopback is always up and is advertised in OSPF.
- **Lesson:** The relay goes where the client broadcasts arrive. Access and trunk ports are Layer 2 and don't take IP commands. The SVI is the VLAN's Layer 3 interface.

### 4. VTP domain typo causing a DTP error

- **Symptom:** `%DTP-5-DOMAINMISMATCH: Unable to perform trunk negotiation on port Gig0/1 because of VTP domain mismatch.`
- **Investigation:** `show vtp status` on both ends of the link showed that the domain names didn't match.
- **Root cause:** A typo in the VTP domain name. VTP domain names are case-sensitive.
- **Fix:** I corrected the domain name. Then I made sure `switchport nonegotiate` was set on the trunk so DTP wasn't running at all.
- **Lesson:** This one error message pointed to two problems: a config typo, and DTP still running on a trunk where it should have been off.

## Concepts this lab cleared up for me

- **SVI vs. physical interface:** Switchports move frames. The SVI gives a VLAN its gateway IP. Physical ports only get IPs when they're converted to routed ports with `no switchport`, as on the CSW1–CSW2 Layer 3 EtherChannel.
- **VTP modes:** Setting the domain name doesn't change the mode. Server is the default, so each switch's role has to be set explicitly.
- **OSPF configuration methods:** Using `network` statements vs. `ip ospf <process> area <area>` on the interface.
- **NAT terms:** Inside local, inside global, outside local, outside global.

## Verification commands I relied on

```
show ip route / show ip route 0.0.0.0
show ip ospf neighbor
show standby brief
show etherchannel summary
show vtp status
show interfaces trunk
show vlan brief
show ip nat translations
show access-lists
show running-config | section <keyword>
```
