# Interfaces and VLANs — Cisco IOS

## Interface basics

```
# Enter interface config
Switch(config)# interface gigabitEthernet 0/1
Switch(config)# interface range gi0/1 - 24    (multiple ports at once)

# Description (always worth setting - saves guessing later)
Switch(config-if)# description Uplink to Core Switch

# Enable / disable a port
Switch(config-if)# no shutdown
Switch(config-if)# shutdown

# Set speed/duplex manually (usually leave on auto unless troubleshooting)
Switch(config-if)# speed 100
Switch(config-if)# duplex full
```

## IP addressing (routers, or switch SVIs/management)

```
# On a router interface
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown

# On a switch management VLAN interface (SVI)
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.10 255.255.255.0
Switch(config-if)# no shutdown
Switch(config)# ip default-gateway 192.168.1.1
```

## VLANs

```
# Create a VLAN
Switch(config)# vlan 10
Switch(config-vlan)# name Sales

# Assign a port to a VLAN (access port)
Switch(config)# interface gi0/5
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

# Trunk port (carries multiple VLANs, e.g. link between switches)
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
Switch(config-if)# switchport trunk native vlan 99

# View VLANs
Switch# show vlan brief
Switch# show interfaces trunk
```

## Inter-VLAN routing (router-on-a-stick, common on small networks)

```
Router(config)# interface gi0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0

Router(config)# interface gi0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
```

## DHCP (small networks, router acting as DHCP server)

```
Router(config)# ip dhcp pool SALES
Router(dhcp-config)# network 192.168.10.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.10.1
Router(dhcp-config)# dns-server 8.8.8.8
Router(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
```
