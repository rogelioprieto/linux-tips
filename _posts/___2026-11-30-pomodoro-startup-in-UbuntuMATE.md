# Fix Focus Timer Autostart & Rendering on Ubuntu MATE 24.04

## Problem
When running **Focus Timer** (`io.github.focustimerhq.FocusTimer`, installed via Flatpak) on **Ubuntu MATE 24.04** (e.g., on a Dell OptiPlex), two issues prevent the app from launching and autostarting properly:

1. **Graphics Rendering Failure (`DRI3` / `MESA-EGL` / Vulkan errors):**
   Older or integrated GPUs often lack full DRI3 or Vulkan support required by GTK4's default hardware-accelerated renderer, causing rendering warnings and startup failures.
2. **Unsupported Autostart Portal (`org.freedesktop.portal.Background`):**
   Focus Timer is a GTK4/libadwaita application built primarily for GNOME. Because Ubuntu MATE uses `xdg-desktop-portal-gtk` on X11 rather than GNOME's background portal (`xdg-desktop-portal-gnome`), the app's built-in "Start at login" toggle fails with `No such interface “org.freedesktop.portal.Background”` and cannot register an autostart entry.

---

## Solution
To resolve both issues cleanly without introducing heavy or incompatible GNOME dependencies onto Ubuntu MATE:

1. **Switch GTK4 to Software Rendering:** Configure a permanent Flatpak environment override so Focus Timer uses the Cairo software renderer (`GSK_RENDERER=cairo`) and software OpenGL (`LIBGL_ALWAYS_SOFTWARE=1`), bypassing hardware `DRI3` and Vulkan requirements.
2. **Use MATE's Native Startup Manager:** Keep the lightweight `xdg-desktop-portal-gtk` backend (avoiding `xdg-desktop-portal-gnome`) and configure autostart directly through **MATE Startup Applications** (`mate-session-properties`) with a brief startup delay so the desktop panel and system tray are ready before the app launches.

---

## Solution Steps

### 1. Ensure `xdg-desktop-portal-gnome` Is Not Installed
If `xdg-desktop-portal-gnome` was installed, remove it to avoid portal timeouts and slow Flatpak startup times on MATE:

```bash
sudo apt remove --purge xdg-desktop-portal-gnome && sudo apt autoremove
```

*(Ensure `xdg-desktop-portal` and `xdg-desktop-portal-gtk` remain installed.)*

---

### 2. Apply Permanent Software Rendering Override for Flatpak
Set the environment variables permanently for the Focus Timer Flatpak package:

```bash
flatpak override --user --env=GSK_RENDERER=cairo --env=LIBGL_ALWAYS_SOFTWARE=1 io.github.focustimerhq.FocusTimer
```

*(Optional)* Verify the override was applied:
```bash
flatpak override --user --show io.github.focustimerhq.FocusTimer
```

---

### 3. Test a Clean Launch
Stop any lingering background instance and verify the app launches without `MESA-EGL` or `DRI3` errors:

```bash
flatpak kill io.github.focustimerhq.FocusTimer
flatpak run io.github.focustimerhq.FocusTimer
```

*(Note: Non-fatal `Gdk-CRITICAL` or `org.freedesktop.portal.Background` warnings in the terminal are expected on MATE/X11 and can be safely ignored.)*

---

### 4. Configure Autostart in MATE Startup Applications
Add Focus Timer manually to MATE's session startup manager:

1. Open **System → Preferences → Personal → Startup Applications** (or run `mate-session-properties` in Terminal).
2. Click **Add**.
3. Enter the following details:
   - **Name:** `Focus Timer`
   - **Command:** `sh -c "sleep 5 && /usr/bin/flatpak run io.github.focustimerhq.FocusTimer"`
   - **Comment:** `Start Focus Timer at login`
4. Click **Add**, then **Close**.
5. Log out and back in (or reboot) to verify Focus Timer launches automatically.

---

## References

AI used: this solution was generated with Google AI.


- **Focus Timer on Flathub:** [Install Focus Timer on Linux (Flathub)](https://flathub.org/en/apps/io.github.focustimerhq.FocusTimer)
- **Focus Timer Source Repository:** [focustimerhq/FocusTimer on GitHub](https://github.com/focustimerhq/FocusTimer)
- **XDG Background Portal Specification:** [org.freedesktop.portal.Background Documentation](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Background.html)
- **XDG Desktop Portal Overview:** [ArchWiki — XDG Desktop Portal](https://wiki.archlinux.org/title/XDG_Desktop_Portal)
- **GTK4 Rendering Backends (`GSK_RENDERER`):** [GNOME Blog — New Renderers for GTK](https://blogs.gnome.org/gtk/2024/01/28/new-renderers-for-gtk/)

---

## Quick Save Command
To save these instructions directly to a file on your Desktop from Terminal, run:

```bash
cat << 'EOF' > ~/Desktop/focus-timer-fix.md
# Fix Focus Timer Autostart & Rendering on Ubuntu MATE 24.04

1. Remove GNOME portal (if installed):
   sudo apt remove --purge xdg-desktop-portal-gnome && sudo apt autoremove

2. Set permanent software rendering for Flatpak:
   flatpak override --user --env=GSK_RENDERER=cairo --env=LIBGL_ALWAYS_SOFTWARE=1 io.github.focustimerhq.FocusTimer

3. Add to MATE Startup Applications (mate-session-properties):
   Name: Focus Timer
   Command: sh -c "sleep 5 && /usr/bin/flatpak run io.github.focustimerhq.FocusTimer"
EOF
```