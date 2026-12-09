# Fixing Temporary Freezes in Caja (Ubuntu MATE 24.04)

Temporary freezes in **Caja** (the file manager on Ubuntu MATE 24.04) that resolve on their own after a few minutes are almost always caused by **a hung background mount/GVfs operation, thumbnail generation, or a D-Bus timeout** (which usually takes 25–90 seconds per timeout).

First, check what actually stalled in your system logs around the time Caja froze, and then apply the most effective fixes.

## 1. Check What Caused the Freeze in Your Logs

Run this command right after a freeze (or for today's boot) to see if Caja, `gvfsd`, or `dbus-daemon` logged a timeout or error:

```bash
journalctl -b | grep -iE "caja|gvfs|timeout|hung|blocked" | tail -n 30
```

## 2. Common Causes & How to Fix Them

### A. Stalled Network Shares or Unreachable Mounts (Most Common)
If you have bookmarked or recently accessed network shares (SMB/Samba, SFTP, NFS), Google Drive/Nextcloud accounts, or a sleeping external USB drive, Caja tries to query them when opening a window or sidebar and hangs until GVfs hits its network timeout.

**Fix:**
1. Open **Caja** -> **Bookmarks** -> **Edit Bookmarks** and remove any stale network locations you no longer use.
2. Reset stuck GVfs background mounts without rebooting:
   ```bash
   systemctl --user restart gvfs-daemon.service
   ```

### B. Broken or Heavy Thumbnail Generation
If you open a folder containing large videos, corrupted PDFs, or massive RAW images, Caja's thumbnailer (`ffmpegthumbnailer` or `atrild`) can lock up the UI thread while trying to render previews.

**Fix:**
1. Clear the corrupted thumbnail cache:
   ```bash
   rm -rf ~/.cache/thumbnails/*
   ```
2. In **Caja**, go to **Edit** -> **Preferences** -> **Preview**, set **Show thumbnails** to **Local Files Only**, and lower **Only for files smaller than** to **10 MB** (or **100 MB**).

### C. `xdg-desktop-portal` / D-Bus Timeout (Known Ubuntu 24.04 Issue)
On Ubuntu 24.04, launching apps or opening file dialogs can freeze for 25–60 seconds if `xdg-desktop-portal` or `xdg-desktop-portal-gtk` stalls waiting for a D-Bus reply.

**Fix:** Ensure the GTK portal backend is installed and restart the user portal service:
```bash
sudo apt update && sudo apt install -y xdg-desktop-portal-gtk
systemctl --user restart xdg-desktop-portal.service
```

### D. Quick Recovery Trick When Caja Freezes
Instead of waiting minutes for Caja to recover, open a terminal (`Ctrl + Alt + T`) and run:

```bash
caja -q && caja &
```

This cleanly restarts Caja and redraws your desktop icons in under two seconds.
