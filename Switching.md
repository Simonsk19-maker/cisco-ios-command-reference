# Switching — Cisco IOS

## Spanning Tree Protocol (STP)

```
# View STP status
Switch# show spanning-tree
Switch# show spanning-tree vlan 10

# Set this switch as the root bridge for a VLAN (lower priority wins)
Switch(config)# spanning-tree vlan 10 root primary

# PortFast - for access ports connected to end devices (PCs), not other switches
Switch(config-if)# spanning-tree portfast
Switch(config-if)# spanning-tree bpduguard enable
```

## Port security

```
# Limit a port to a specific number of MAC addresses (stop rogue devices/loops)
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# switchport port-security violation shutdown
Switch(config-if)# switchport port-security mac-address sticky

# View port security status
Switch# show port-security
Switch# show port-security interface gi0/5

# Re-enable a port that's gone into err-disabled from a violation
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
```

## EtherChannel (link aggregation / bonding multiple physical links)

```
Switch(config)# interface range gi0/1 - 2
Switch(config-if-range)# channel-group 1 mode active   (LACP)
Switch(config-if-range)# channel-group 1 mode desirable (PAgP, Cisco-only)

# View status
Switch# show etherchannel summary
```

## MAC address table

```
# View the MAC address table (which port each device is on)
Switch# show mac address-table

# Find a specific MAC address
Switch# show mac address-table address 0011.2233.4455

# Clear the table (forces relearning - useful after moving cables around)
Switch# clear mac address-table dynamic
```

## Neighbor discovery (mapping out what's connected to what)

```
Switch# show cdp neighbors
Switch# show cdp neighbors detail
Switch# show lldp neighbors     (non-Cisco-aware equivalent, if enabled)
```
