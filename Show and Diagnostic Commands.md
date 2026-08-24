# Show and Diagnostic Commands — Cisco IOS

The commands actually reached for most during troubleshooting.

## The essentials

```
show running-config          Current active configuration
show startup-config          Configuration that will load on next boot
show version                 IOS version, uptime, hardware, licensing
show ip interface brief      Quick view of every interface: IP, status, protocol
show interfaces gi0/1        Detailed stats for one interface (errors, drops, speed)
show interfaces status       Compact view: port, VLAN, speed/duplex, link status
```

## Interface health / troubleshooting a "port doesn't work" call

```
show interfaces gi0/1
   -> check: "line protocol is up/down", input/output errors, CRC errors, collisions

show interfaces gi0/1 counters errors
show interfaces description
```

## Layer 2

```
show vlan brief
show interfaces trunk
show mac address-table
show spanning-tree
show etherchannel summary
show cdp neighbors detail
```

## Layer 3 / routing

```
show ip route
show ip interface brief
show ip protocols
show ip ospf neighbor
show arp
```

## Access lists / security

```
show access-lists
show ip access-lists
show port-security
show port-security interface gi0/5
show users                    Who's currently logged into the device
```

## Performance / resource health

```
show processes cpu
show processes cpu history
show memory statistics
show environment              Temperature/fan/power status (on supported hardware)
```

## Logging

```
show logging
show logging | include %LINK   Filter for link up/down events
terminal monitor                See log messages live in the current SSH/console session
```

## Comparing configs

```
show archive config differences   (if config archiving is enabled)
more flash:                        List files in flash storage
```
