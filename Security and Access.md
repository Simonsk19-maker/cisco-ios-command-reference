# Security and Access — Cisco IOS

## Passwords

```
# Enable password (plaintext in config - avoid, use enable secret instead)
Router(config)# enable password cisco123

# Enable secret (encrypted, takes priority over enable password if both set)
Router(config)# enable secret StrongerPassword123

# Encrypt any plaintext passwords still in the config
Router(config)# service password-encryption
```

## Console and VTY (Telnet/SSH) lines

```
# Console port password
Router(config)# line console 0
Router(config-line)# password cisco123
Router(config-line)# login

# VTY lines (remote access - Telnet/SSH)
Router(config)# line vty 0 4
Router(config-line)# password cisco123
Router(config-line)# login
Router(config-line)# transport input ssh    (SSH only, disable Telnet - recommended)
```

## SSH setup (recommended over Telnet, which sends everything in plaintext)

```
Router(config)# hostname Router1
Router(config)# ip domain-name example.local
Router(config)# crypto key generate rsa
   (choose at least 2048 bits when prompted)

Router(config)# username admin privilege 15 secret StrongPassword123
Router(config)# line vty 0 4
Router(config-line)# login local
Router(config-line)# transport input ssh
```

## AAA basics (centralised login via RADIUS/TACACS+, larger networks)

```
Router(config)# aaa new-model
Router(config)# radius server RADIUS1
Router(config-radius-server)# address ipv4 192.168.1.5
Router(config-radius-server)# key SharedSecret123
Router(config)# aaa authentication login default group radius local
```

## Locking down unused ports

```
Switch(config)# interface range gi0/10 - 24
Switch(config-if-range)# shutdown
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 999    (unused/blackhole VLAN)
```
