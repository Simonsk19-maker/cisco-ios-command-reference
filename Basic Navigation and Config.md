# Basic Navigation and Config — Cisco IOS

## The modes

```
Switch>                    User EXEC mode - very limited, mostly show commands
Switch> enable              -> Privileged EXEC mode
Switch#                    Privileged EXEC - full show/diagnostic access
Switch# configure terminal  -> Global Configuration mode
Switch(config)#            Global config - device-wide settings
Switch(config)# interface gi0/1  -> Interface Configuration mode
Switch(config-if)#         Interface config - settings for one port
Switch(config)# line vty 0 4     -> Line Configuration mode
Switch(config-line)#       Line config - console/vty/aux settings
```

Getting back out a level: `exit`. Getting straight back to privileged
EXEC from anywhere: `end` or `Ctrl+Z`.

## Help and editing

```
?                    Show available commands at the current level
show ?               Show what can follow "show"
interface g?         Tab-style partial help - shows matches
Tab                  Auto-complete a command
Ctrl+A / Ctrl+E      Jump to start/end of the line
Ctrl+W                Delete the last word typed
no <command>          Undo/remove a config line (e.g. "no shutdown")
```

## Hostname and basic identity

```
Switch(config)# hostname CoreSwitch01
CoreSwitch01(config)# banner motd # Authorized access only #
```

## Saving configuration

```
# Save running config to startup config (survives a reboot)
CoreSwitch01# copy running-config startup-config
CoreSwitch01# write memory      (older/shorter equivalent)

# See the difference between what's running and what's saved
CoreSwitch01# show running-config
CoreSwitch01# show startup-config
```

**Important habit**: changes made in config mode take effect
immediately but are lost on reboot until `copy running-config
startup-config` is run - always save once a change is confirmed good.
