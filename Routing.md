# Routing — Cisco IOS

## Static routes

```
# Route a whole network to a next-hop gateway
Router(config)# ip route 192.168.20.0 255.255.255.0 192.168.1.254

# Default route (send anything not otherwise matched out this gateway)
Router(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.254

# View the routing table
Router# show ip route
Router# show ip route static
```

## OSPF (common on medium-sized networks)

```
Router(config)# router ospf 1
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0
Router(config-router)# network 192.168.10.0 0.0.0.255 area 0

# View OSPF status
Router# show ip ospf neighbor
Router# show ip protocols
```

## EIGRP (Cisco-proprietary, still seen on older networks)

```
Router(config)# router eigrp 100
Router(config-router)# network 192.168.1.0 0.0.0.255
Router(config-router)# no auto-summary

Router# show ip eigrp neighbors
```

## General routing diagnostics

```
Router# show ip route
Router# show ip interface brief          (quick view of every interface's IP + status)
Router# traceroute 8.8.8.8
Router# ping 8.8.8.8

# Verify a specific route is being used and why
Router# show ip route 192.168.20.5
```
