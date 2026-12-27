# Configuration

## Static routing

I configured a summary route from R2 to R1.

ip route 192.168.0.0 255.255.255.128 10.0.0.1

## Trunking

interface fa0/4  
switchport mode trunk  
switchport trunk allowed vlan 1,11,12

## Router subinterfaces

These are the configurations visible in my original R1 screenshot.

interface GigabitEthernet0/0.11  
encapsulation dot1Q 11  
ip address 172.16.11.1 255.255.255.0

interface GigabitEthernet0/0.12  
encapsulation dot1Q 12  
ip address 172.16.12.1 255.255.255.0

## Verification commands

show ip interface brief  
show ip route  
show vlan brief  
show interfaces trunk  
show spanning-tree  
show running-config
