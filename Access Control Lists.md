# Access Control Lists (ACLs) — Cisco IOS

ACLs are processed top-down, first match wins, with an implicit "deny
all" at the end of every ACL - always end with an explicit `permit` for
anything that should still get through, if that's the intent.

## Standard ACLs (source IP only, numbered 1-99)

```
Router(config)# access-list 10 permit 192.168.1.0 0.0.0.255
Router(config)# access-list 10 deny any

# Apply it to an interface
Router(config-if)# ip access-group 10 in
```

## Extended ACLs (source/destination, protocol, port - numbered 100-199, or named)

```
# Named extended ACL - easier to read and edit than numbered
Router(config)# ip access-list extended BLOCK-TELNET
Router(config-ext-nacl)# deny tcp any any eq 23
Router(config-ext-nacl)# permit ip any any

# Apply it
Router(config-if)# ip access-group BLOCK-TELNET in

# Allow only a specific host to reach a specific service
Router(config)# ip access-list extended ALLOW-RDP
Router(config-ext-nacl)# permit tcp host 192.168.1.50 host 192.168.1.10 eq 3389
Router(config-ext-nacl)# deny tcp any host 192.168.1.10 eq 3389
Router(config-ext-nacl)# permit ip any any
```

## Wildcard masks (the reverse of a subnet mask - this trips people up)

```
255.255.255.0  subnet mask  ->  0.0.0.255  wildcard mask
255.255.255.192            ->  0.0.0.63
255.255.0.0                ->  0.0.255.255
host 192.168.1.10          ->  shorthand for 192.168.1.10 0.0.0.0
any                        ->  shorthand for 0.0.0.0 255.255.255.255
```

## Viewing and editing

```
# View all ACLs and their hit counters
Router# show access-lists
Router# show ip access-lists

# See which ACL is applied to which interface
Router# show ip interface gi0/1 | include access list

# Edit a named ACL - insert/remove specific lines by sequence number
Router(config)# ip access-list extended BLOCK-TELNET
Router(config-ext-nacl)# show
Router(config-ext-nacl)# no 10           (removes sequence number 10)
Router(config-ext-nacl)# 5 permit tcp any any eq 22   (inserts before existing line 10)
```
