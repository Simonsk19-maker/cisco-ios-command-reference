# Saving, Backup, and Recovery — Cisco IOS

## Saving configuration (do this after every confirmed-good change)

```
copy running-config startup-config
write memory        (shorter, older equivalent)
```

## Backing up config off the device (do this regularly, not just when something breaks)

```
# To a TFTP server
copy running-config tftp
copy startup-config tftp

# To a USB/flash drive if the device has a slot
copy running-config usbflash0:backup-config.txt

# Just view it to copy/paste manually somewhere safe
show running-config
```

## Restoring a saved config

```
copy tftp running-config
copy tftp startup-config
```

## Rolling back a bad change (if config archiving is set up)

```
configure replace flash:backup-config.txt
```

## Password recovery (physical/console access required, device-dependent - broadly)

```
1. Reboot the device
2. Interrupt the boot sequence (Ctrl+Break, or the documented key for the
   specific model) to enter ROMMON
3. Set the config register to ignore startup-config on boot:
   rommon> confreg 0x2142
   rommon> reset
4. Device boots with no saved config - copy startup-config to
   running-config, THEN change/remove the password:
   Router# copy startup-config running-config
   Router(config)# enable secret NewPassword123
5. Set the config register back to normal (0x2102) so it boots normally
   next time, then save:
   Router(config)# config-register 0x2102
   Router# copy running-config startup-config
```

**Note**: exact key combination and default config register value vary
by model - check the specific device's documentation before relying on
this in a real recovery, this is the general shape of the process.

## Rebooting

```
reload
   -> confirms, then reboots. Always "copy running-config startup-config"
      first unless the intent is specifically to discard unsaved changes.
```
