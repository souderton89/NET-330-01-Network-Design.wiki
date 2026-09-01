# Cisco Password Recovery Guide
### Catalyst 3750 Switch & 1841 Router

## Setup

- Console cable connected to the device's console port
- PuTTY (or another terminal emulator)
- Serial settings: **9600 baud**, COM port from Device Manager → Ports (COM & LPT)

---

## Catalyst 3750 Switch

The 3750 has no shutdown command — power is controlled by plugging/unplugging the cord.

**1. Enter recovery mode**
- Unplug the power cord.
- Hold the **Mode** button on the front-left panel.
- While holding it, plug the power back in.
- Keep holding until the SYST LED flashes amber, then turns solid green.
- You'll land at a `switch:` prompt.

**2. Bypass the startup config**
```bash
flash_init
dir flash:
rename flash:config.text flash:config.old
boot
```
At `Would you like to enter the initial configuration dialog?` → type `no`

**3. Restore config and set new password**
```bash
enable
rename flash:config.old flash:config.text
copy flash:config.text system:running-config
configure terminal
enable secret [your-new-password]
end
copy running-config startup-config
```

**4. Test it**
```bash
disable
enable
```
Enter the new password (it won't display on screen — that's normal).

---

## Cisco 1841 Router

**1. Interrupt the boot sequence**
- Power the router off, then back on.
- Immediately press `Ctrl + Break` repeatedly within the first 60 seconds.
  - Laptop: try `Fn + Ctrl + Pause/Break` or `Ctrl + Shift + Esc`
- You'll land at `rommon 1 >`

**2. Change the configuration register**
```bash
confreg 0x2142
reset
```
At `Would you like to enter the initial configuration dialog?` → type `no`, then press Enter at `Press RETURN to get started.`

**3. Restore config, set password, fix register**
```bash
enable
copy startup-config running-config
configure terminal
enable secret [your-new-password]
config-register 0x2102
end
copy running-config startup-config
```
⚠️ `config-register 0x2102` is critical — skip it and the router keeps ignoring its saved config every reboot.

If you see `%% Non-volatile configuration memory invalid or not present`, there's no startup-config to load. Skip `copy startup-config running-config` and go straight to setting the password and register.

**4. Test it**
- Power-cycle the router.
- It should boot straight to a normal prompt (no config dialog).
- At `Router>`, type `enable` and enter your new password.
- Landing at `Router#` confirms it worked.

---

## Notes
- PuTTY doesn't show password characters as you type — expected behavior, not a bug.
- Always confirm the router register is back to `0x2102`, or the reset won't persist.