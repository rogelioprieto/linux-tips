# Blocking D-Bus `ClientAdded`/`ClientRemoved` Signal Flood for Snap Apps on Ubuntu MATE 24.04

## Problem

On Ubuntu MATE 24.04, `mate-session` repeatedly broadcasts `ClientAdded` and `ClientRemoved` signals over the `org.gnome.SessionManager` D-Bus interface. When Snap applications (such as Chromium Snap) are running, AppArmor blocks them from receiving these signals (`apparmor="DENIED"`), triggering an infinite retry loop that floods `dbus-daemon` (generating hundreds of messages per minute). This D-Bus saturation causes GTK3 applications that rely on single-instance D-Bus registration—such as the **Caja** file manager—to hang, freeze, or fail with `Could not register the application: Timeout was reached`.

## Solution

Create a custom user-level D-Bus session policy configuration file (`~/.local/share/dbus-1/session.d/block-session-spam.conf`) that explicitly denies delivery of the `ClientAdded` and `ClientRemoved` signals on the `org.gnome.SessionManager` interface before they reach confined Snap processes. Reloading the D-Bus daemon applies the filter immediately across all Snap apps in the user session without affecting MATE desktop functionality or standard `.deb`/Flatpak applications.

## Step-by-step

### 1. Create the D-Bus session policy directory and configuration file
Create the local session configuration directory and open a new policy file:

```bash
mkdir -p ~/.local/share/dbus-1/session.d
nano ~/.local/share/dbus-1/session.d/block-session-spam.conf
```

### 2. Add the XML filter policy
Paste the following XML policy into `block-session-spam.conf`, then save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`):

```xml
<!DOCTYPE busconfig PUBLIC "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
 "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
<busconfig>
  <policy context="default">
    <deny receive_interface="org.gnome.SessionManager" receive_member="ClientAdded"/>
    <deny receive_interface="org.gnome.SessionManager" receive_member="ClientRemoved"/>
  </policy>
</busconfig>
```

### 3. Reload the D-Bus user session configuration
Instruct the running user `dbus-daemon` to reload its configuration immediately (or log out and log back in):

```bash
dbus-send --session --dest=org.freedesktop.DBus --type=method_call --print-reply /org/freedesktop/DBus org.freedesktop.DBus.ReloadConfig
```

### 4. Verify that the D-Bus flood has stopped
Wait 15 seconds and check the `journalctl` logs to confirm `ClientAdded` signals are no longer flooding the session bus:

```bash
journalctl -b --since "15 seconds ago" | grep "ClientAdded" | wc -l
```

* **Expected result:** `0` (or `1` immediately after reloading, dropping to `0` thereafter).

### Optional: Revert the change
If you ever need to remove this filter, delete the configuration file and reload D-Bus:

```bash
rm -f ~/.local/share/dbus-1/session.d/block-session-spam.conf
dbus-send --session --dest=org.freedesktop.DBus --type=method_call --print-reply /org/freedesktop/DBus org.freedesktop.DBus.ReloadConfig
```

## Links or references

* **D-Bus Specification & Daemon Configuration (`dbus-daemon`):** Local session policy drop-in directory (`~/.local/share/dbus-1/session.d/`) and `org.freedesktop.DBus.ReloadConfig` method.
* **Systemd Journal (`journalctl`):** Used to audit `apparmor="DENIED"` D-Bus signal logs (`journalctl -b --since "15 seconds ago"`).
* **Affected Components on Ubuntu MATE 24.04:** `mate-session` (`org.gnome.SessionManager`), `snap.chromium.chromium`, and `caja` (MATE File Manager).
