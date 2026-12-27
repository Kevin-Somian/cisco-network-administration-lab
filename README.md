# Cisco Network Administration Lab

Kevin Somian | SAT2343 Network Administration 1

## Purpose

The purpose of these labs was to build and troubleshoot networks in Cisco Packet Tracer. I worked with subnetting, static routing, DHCP, DHCP relay, VLANs, trunking and Spanning Tree Protocol. I wanted to understand how devices communicate across different networks and what to check when they cannot communicate.

## Subnetting and routing

I used VLSM to divide the network based on how many hosts each LAN needed instead of giving every LAN the same amount of addresses.

| Network | Subnet | Gateway | Broadcast |
| --- | --- | --- | --- |
| LAN A | 192.168.0.0/26 | 192.168.0.1 | 192.168.0.63 |
| LAN B | 192.168.0.64/27 | 192.168.0.65 | 192.168.0.95 |
| LAN C | 192.168.0.128/26 | 192.168.0.129 | 192.168.0.191 |
| LAN D | 192.168.0.192/28 | 192.168.0.193 | 192.168.0.207 |
| R1 to R2 | 10.0.0.0/30 | R1 .1 / R2 .2 | 10.0.0.3 |

I configured static routes between the routers. For example, R2 used a summarized route to reach the networks connected to R1.

ip route 192.168.0.0 255.255.255.128 10.0.0.1

## DHCP and DHCP relay

I configured DHCP locally and then worked with DHCP relay so that devices on a different network could receive addresses from a central DHCP server. I used simulation mode to inspect Discover, Offer, Request and Acknowledgment messages. I learned that the relay forwards DHCP traffic to the server as unicast instead of expecting the original broadcast to cross a router.

PC2 received 192.168.0.139/26 with gateway 192.168.0.129 and successfully pinged PC0 at 192.168.0.11. PC5 also reached PC0.

## VLANs and inter-VLAN routing

In a separate switching lab I configured VLAN 11 for Faculty and VLAN 12 for Staff. I used trunk ports to carry multiple VLANs between devices and router subinterfaces to allow communication between the two VLANs.

On DSW2 I configured Fa0/4 as a trunk and allowed VLANs 1, 11 and 12.

interface fa0/4  
switchport mode trunk  
switchport trunk allowed vlan 1,11,12

I used these commands to verify my configuration.

show vlan brief  
show interfaces trunk  
show running-config

![Trunk ports and allowed VLANs on DSW2](trunk-verification.png)

## Spanning Tree Protocol

I checked the switch topology and used show spanning-tree to understand the root bridge, root ports and blocked ports. The point of this exercise was to understand why a redundant connection may not forward traffic and how STP prevents Layer 2 loops.

## Testing and troubleshooting

While testing communication between VLANs I initially received timeouts. I checked my configuration and repeated the ping. The final test from FAC_1 to the Staff device at 172.16.12.5 returned four replies with no packet loss.

![Inter-VLAN ping showing initial timeouts and successful final test](inter-vlan-ping.png)

## What I learned

The biggest thing I learned was to troubleshoot one step at a time. I check whether the devices have the correct IP address and gateway first. Then I check the switch ports, VLANs, trunks and routes before making changes. These labs helped me understand how the different parts of a network work together instead of just memorizing the commands.

All addresses and screenshots are from simulated classroom networks.
