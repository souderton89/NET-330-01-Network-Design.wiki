<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NET-330 — Week 01</h1>
<h2>Password Recovery Labs: Catalyst 3750 Switch &amp; Cisco 1841 Router</h2>
<p>This week's hands-on assignment covered password recovery on two Cisco devices: a Catalyst 3750 switch and a Cisco 1841 router. Both procedures require physical console access and interrupting the normal boot process.</p>
<blockquote>
<p><strong>Sources:</strong> Google, <a href="https://community.cisco.com/">Cisco Community</a></p>
</blockquote>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#prerequisites">Prerequisites</a>
<ul>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#finding-your-com-port">Finding Your COM Port</a></li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#putty-serial-settings">PuTTY Serial Settings</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#1-catalyst-3750-switch--password-recovery">1. Catalyst 3750 Switch — Password Recovery</a></li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#2-cisco-1841-router--password-recovery">2. Cisco 1841 Router — Password Recovery</a></li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#notes">Notes</a></li>
</ul>
<hr>
<h2>Prerequisites</h2>
<ul>
<li>Console cable connected from your PC to the device's console port</li>
<li><a href="https://www.putty.org/">PuTTY</a> (or another terminal emulator)</li>
<li>Device's COM port number (Windows)</li>
</ul>
<h3>Finding Your COM Port</h3>
<ol>
<li>Press <code>Win + X</code> → select <strong>Device Manager</strong></li>
<li>Expand <strong>Ports (COM &amp; LPT)</strong></li>
<li>Note the COM number next to your USB-to-serial adapter (e.g. <code>COM3</code>, <code>COM4</code>)</li>
</ol>
<h3>PuTTY Serial Settings</h3>

Setting | Value
-- | --
Connection type | Serial
Serial line | Your COM port (e.g. COM3)
Speed (baud) | 9600


<hr>
<h2>1. Catalyst 3750 Switch — Password Recovery</h2>
<blockquote>
<p>The 3750 has no power switch or shutdown command — power is controlled entirely by plugging/unplugging the power cord.</p>
</blockquote>
<h3>Step 1: Enter Recovery Mode</h3>
<ol>
<li>Unplug the power cord from the back of the switch.</li>
<li>Press and hold the physical <strong>Mode</strong> button on the front-left panel.</li>
<li>While still holding <strong>Mode</strong>, plug the power cord back in.</li>
<li>Keep holding <strong>Mode</strong> until the <strong>SYST</strong> LED flashes amber, then turns solid green, then release.</li>
<li>PuTTY should now show a <code>switch:</code> prompt.</li>
</ol>
<h3>Step 2: Bypass the Startup Config</h3>
<pre><code class="language-bash">flash_init
dir flash:
rename flash:config.text flash:config.old
boot
</code></pre>
<p>When prompted <code>Would you like to enter the initial configuration dialog? [yes/no]:</code> → type <code>no</code></p>
<h3>Step 3: Restore Config &amp; Set New Password</h3>
<pre><code class="language-bash">enable
rename flash:config.old flash:config.text
copy flash:config.text system:running-config
configure terminal
enable secret [your-new-password]
end
copy running-config startup-config
</code></pre>
<h3>Step 4: Test It</h3>
<pre><code class="language-bash">disable
enable
</code></pre>
<p>Enter the new password when prompted (input will not display on screen — this is normal).</p>
<p><strong>Result:</strong> Password reset, original configuration preserved, changes saved to startup-config.</p>
<hr>
<h2>2. Cisco 1841 Router — Password Recovery</h2>
<h3>Step 1: Interrupt the Boot Sequence</h3>
<ol>
<li>Move the console cable to the 1841's console port.</li>
<li>Power the router off, then back on.</li>
<li>Immediately press <code>Ctrl + Break</code> repeatedly within the first 60 seconds.
<ul>
<li>Laptop keyboards: try <code>Fn + Ctrl + Pause/Break</code> or <code>Ctrl + Shift + Esc</code></li>
</ul>
</li>
<li>You should land at a <code>rommon 1 &gt;</code> prompt.</li>
</ol>
<h3>Step 2: Change the Configuration Register</h3>
<pre><code class="language-bash">confreg 0x2142
reset
</code></pre>
<p>This tells the router to ignore its saved startup config on the next boot.</p>
<ul>
<li>When prompted <code>Would you like to enter the initial configuration dialog? [yes/no]:</code> → type <code>no</code></li>
<li>Press <strong>Enter</strong> at <code>Press RETURN to get started.</code></li>
</ul>
<h3>Step 3: Restore Config, Set Password, Fix Register</h3>
<pre><code class="language-bash">enable
copy startup-config running-config
configure terminal
enable secret [your-new-password]
config-register 0x2102
end
copy running-config startup-config
</code></pre>
<blockquote>
<p><strong><code>config-register 0x2102</code> is critically important.</strong> Skipping it means the router will keep ignoring its saved config on every future reboot.</p>
</blockquote>
<h4>If you see: <code>%% Non-volatile configuration memory invalid or not present.</code></h4>
<p>This means there's no existing startup-config to load (fresh/erased device). Skip the <code>copy startup-config running-config</code> step and go straight to:</p>
<pre><code class="language-bash">configure terminal
enable secret [your-new-password]
config-register 0x2102
end
copy running-config startup-config
</code></pre>
<h3>Step 4: Test It</h3>
<ol>
<li>Power-cycle the router (off → wait 5 sec → on).</li>
<li>Confirm it boots straight to a normal prompt (no initial config dialog).</li>
<li>At <code>Router&gt;</code>, type:</li>
</ol>
<pre><code class="language-bash">enable
</code></pre>
<ol start="4">
<li>Enter your new password when prompted.</li>
</ol>
<p><strong>Result:</strong> If you land at <code>Router#</code>, the password was saved correctly, and the boot register is back to normal (<code>0x2102</code>).</p>
<hr>
<h2>Notes</h2>
<ul>
<li>Passwords never echo to the terminal in PuTTY — this is expected Cisco behavior, not a bug.</li>
<li>Neither device has a graceful shutdown command; power is cut directly via cord/switch.</li>
<li>Always confirm the register is restored to <code>0x2102</code> on routers, or the fix won't persist across reboots.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># NET-330 — Week 01

## Password Recovery Labs: Catalyst 3750 Switch & Cisco 1841 Router

This week's hands-on assignment covered password recovery on two Cisco devices: a Catalyst 3750 switch and a Cisco 1841 router. Both procedures require physical console access and interrupting the normal boot process.

> **Sources:** Google, [[Cisco Community](https://community.cisco.com/)](https://community.cisco.com/)

## Table of Contents

- [[Prerequisites](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#prerequisites)](#prerequisites)
  - [[Finding Your COM Port](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#finding-your-com-port)](#finding-your-com-port)
  - [[PuTTY Serial Settings](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#putty-serial-settings)](#putty-serial-settings)
- [[1. Catalyst 3750 Switch — Password Recovery](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#1-catalyst-3750-switch--password-recovery)](#1-catalyst-3750-switch--password-recovery)
- [[2. Cisco 1841 Router — Password Recovery](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#2-cisco-1841-router--password-recovery)](#2-cisco-1841-router--password-recovery)
- [[Notes](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#notes)](#notes)

---

## Prerequisites

- Console cable connected from your PC to the device's console port
- [[PuTTY](https://www.putty.org/)](https://www.putty.org/) (or another terminal emulator)
- Device's COM port number (Windows)

### Finding Your COM Port

1. Press `Win + X` → select **Device Manager**
2. Expand **Ports (COM & LPT)**
3. Note the COM number next to your USB-to-serial adapter (e.g. `COM3`, `COM4`)

### PuTTY Serial Settings

| Setting | Value |
|---|---|
| Connection type | Serial |
| Serial line | Your COM port (e.g. `COM3`) |
| Speed (baud) | `9600` |

---

## 1. Catalyst 3750 Switch — Password Recovery

> The 3750 has no power switch or shutdown command — power is controlled entirely by plugging/unplugging the power cord.

### Step 1: Enter Recovery Mode

1. Unplug the power cord from the back of the switch.
2. Press and hold the physical **Mode** button on the front-left panel.
3. While still holding **Mode**, plug the power cord back in.
4. Keep holding **Mode** until the **SYST** LED flashes amber, then turns solid green, then release.
5. PuTTY should now show a `switch:` prompt.

### Step 2: Bypass the Startup Config

```bash
flash_init
dir flash:
rename flash:config.text flash:config.old
boot
```

When prompted `Would you like to enter the initial configuration dialog? [yes/no]:` → type `no`

### Step 3: Restore Config & Set New Password

```bash
enable
rename flash:config.old flash:config.text
copy flash:config.text system:running-config
configure terminal
enable secret [your-new-password]
end
copy running-config startup-config
```

### Step 4: Test It

```bash
disable
enable
```

Enter the new password when prompted (input will not display on screen — this is normal).

**Result:** Password reset, original configuration preserved, changes saved to startup-config.

---

## 2. Cisco 1841 Router — Password Recovery

### Step 1: Interrupt the Boot Sequence

1. Move the console cable to the 1841's console port.
2. Power the router off, then back on.
3. Immediately press `Ctrl + Break` repeatedly within the first 60 seconds.
   - Laptop keyboards: try `Fn + Ctrl + Pause/Break` or `Ctrl + Shift + Esc`
4. You should land at a `rommon 1 >` prompt.

### Step 2: Change the Configuration Register

```bash
confreg 0x2142
reset
```

This tells the router to ignore its saved startup config on the next boot.

- When prompted `Would you like to enter the initial configuration dialog? [yes/no]:` → type `no`
- Press **Enter** at `Press RETURN to get started.`

### Step 3: Restore Config, Set Password, Fix Register

```bash
enable
copy startup-config running-config
configure terminal
enable secret [your-new-password]
config-register 0x2102
end
copy running-config startup-config
```

> **`config-register 0x2102` is critically important.** Skipping it means the router will keep ignoring its saved config on every future reboot.

#### If you see: `%% Non-volatile configuration memory invalid or not present.`

This means there's no existing startup-config to load (fresh/erased device). Skip the `copy startup-config running-config` step and go straight to:

```bash
configure terminal
enable secret [your-new-password]
config-register 0x2102
end
copy running-config startup-config
```

### Step 4: Test It

1. Power-cycle the router (off → wait 5 sec → on).
2. Confirm it boots straight to a normal prompt (no initial config dialog).
3. At `Router>`, type:

```bash
enable
```

4. Enter your new password when prompted.

**Result:** If you land at `Router#`, the password was saved correctly, and the boot register is back to normal (`0x2102`).

---

## Notes

- Passwords never echo to the terminal in PuTTY — this is expected Cisco behavior, not a bug.
- Neither device has a graceful shutdown command; power is cut directly via cord/switch.
- Always confirm the register is restored to `0x2102` on routers, or the fix won't persist across reboots.