# Fixing Dual-Monitor Screen Tearing and Caja Freezes on Ubuntu MATE 24.04

## Problem

On **Ubuntu MATE 24.04** running on a **Dell OptiPlex 7060 SFF** (Mesa Intel® UHD Graphics 630 CFL GT2) with two mixed-orientation monitors—a horizontal left monitor (**Dell U2415b** on `HDMI-1`) and a vertical/rotated right monitor (**Dell U2412Mb** on `DP-2`)—two connected issues occurred:

1. **Rotated Monitor Tearing on X11:** Dragging windows across the vertical right monitor (`DP-2`) caused severe screen tearing because Xorg 21.1's `modesetting` driver lacks `TearFree` rotation shadow-buffer support and X11 composites both displays into a single unified framebuffer.
2. **Caja File Manager Freezes & D-Bus Timeouts:** While resolving the display behavior and running Chromium Snap alongside MATE, **Caja** randomly froze and failed to open (`Could not register the application: Timeout was reached`). Logs revealed two causes:
   - `mate-session` was broadcasting hundreds of `org.gnome.SessionManager` (`ClientAdded` / `ClientRemoved`) signals per minute, triggering continuous `apparmor="DENIED"` rejections against `snap.chromium.chromium` (~959 events/min) and saturating the user `dbus-daemon`.
   - `gvfsd-network` stalled attempting to spawn a missing `wsdd` daemon (`Failed to execute child process “wsdd”`).

---

## Solution

To eliminate both the rotated-monitor tearing and the Caja freezes without switching desktop environments or removing Chromium Snap:

1. **Eliminate Window-Drag Tearing on X11:** Configure Marco to hide window contents while dragging (`reduced-resources`), match refresh rates (`59.95 Hz`) across both monitors, and use **Marco (built-in: Xpresent)** (or **Marco (No compositor)**) to avoid Picom GLX window-maximize deadlocks.
2. **Stop the D-Bus Session Flood:** Create a local D-Bus session policy filter (`~/.local/share/dbus-1/session.d/block-session-spam.conf`) to drop `ClientAdded` and `ClientRemoved` signals at the `dbus-daemon` level before they reach Snap applications and trigger AppArmor denials.
3. **Resolve GVfs & Caja Background Hangs:** Install `wsdd` for clean network discovery, disable Caja's desktop icon canvas across the mixed-orientation dual monitors, and reset any corrupted Caja session state.

---

## Step-by-Step

### Part 1: Fix Vertical Monitor Tearing & Window Maximize Freezes

1. **Match both monitors to the exact same refresh rate (`59.95 Hz`)** via **Displays** (*System > Preferences > Hardware > Displays*) or terminal:
   ```bash
   xrandr --output HDMI-1 --rate 59.95 --output DP-2 --rate 59.95
   ```

2. **Hide window contents while dragging** to prevent tearing across the rotated right display (`DP-2`):
   ```bash
   gsettings set org.mate.Marco.general reduced-resources true
   ```
   *(Or check **Do not show window content when moving windows** in **MATE Tweak > Windows**.)*

3. **Set the window manager to `Marco (built-in: Xpresent)`** in **MATE Tweak** (*System > Preferences > Look and Feel > MATE Tweak > Windows*) to prevent GTK3/Caja maximize freezes caused by Picom GLX.

---

### Part 2: Fix Caja Freezes & Stop the D-Bus Flood

1. **Install `wsdd`** so `gvfsd-network` does not stall when Caja initializes:
   ```bash
   sudo apt update && sudo apt install wsdd
   ```

2. **Disable desktop icon drawing in Caja** to prevent dual-monitor canvas deadlocks:
   ```bash
   gsettings set org.mate.background show-desktop-icons false
   ```

3. **Create a D-Bus session policy filter** to block `ClientAdded` and `ClientRemoved` signal spam from reaching Snap apps:
   ```bash
   mkdir -p ~/.local/share/dbus-1/session.d
   cat << 'EOF' > ~/.local/share/dbus-1/session.d/block-session-spam.conf
   <!DOCTYPE busconfig PUBLIC "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
    "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
   <busconfig>
     <policy context="default">
       <deny receive_interface="org.gnome.SessionManager" receive_member="ClientAdded"/>
       <deny receive_interface="org.gnome.SessionManager" receive_member="ClientRemoved"/>
     </policy>
   </busconfig>
   EOF
   ```

4. **Reload the user D-Bus configuration:**
   ```bash
   dbus-send --session --dest=org.freedesktop.DBus --type=method_call --print-reply /org/freedesktop/DBus org.freedesktop.DBus.ReloadConfig
   ```

5. **Reset Caja's configuration and restart it cleanly:**
   ```bash
   killall -9 caja
   rm -rf ~/.config/caja
   nohup caja >/dev/null 2>&1 &
   ```

6. **Verify the D-Bus flood has stopped** (wait 15 seconds, then run):
   ```bash
   journalctl -b --since "15 seconds ago" | grep "ClientAdded" | wc -l
   ```
   *Expected output:* `0`

---

## Links or References

- **D-Bus Configuration File Specification (`dbus-daemon` policy rules):** https://dbus.freedesktop.org/doc/dbus-daemon.1.html
- **Xorg `modesetting` Driver Manual:** https://manpages.ubuntu.com/manpages/noble/man4/modesetting.4.html
- **Ubuntu MATE Desktop Documentation & MATE Tweak:** https://ubuntu-mate.org/
- **Snapcraft AppArmor & D-Bus Mediation Overview:** https://snapcraft.io/docs/debug-snaps
