# Ubuntu MATE 24.04 Disk Cleanup Guide

## Problem
The root partition (`/dev/sdb4`, 170 GB total) on an **Ubuntu MATE 24.04** system was critically low on available storage, leaving only **5.5 GB** free. Insufficient free disk space prevents safe kernel and system updates, causes browser and desktop slowdowns, and limits space for virtual machines or new desktop environments.

## Solution
A targeted, non-destructive cleanup strategy was executed to reclaim disk space without removing personal files, bookmarks, browser extensions, or active virtual machines:
1. **System-level package and log cleanup:** Purged orphaned APT dependencies, cached `.deb` packages, disabled Snap package revisions, oversized `systemd` journal logs, and user thumbnail caches.
2. **Disk usage profiling:** Audited the `/home` directory using `du` and `sort` to identify the largest space consumers (`Windows10-21H1.qcow2` at 50 GB, VirtualBox VM files at 13 GB, Trash at 3.4 GB, and Chromium Snap `Profile 5` at 2.8 GB).
3. **Safe browser cache cleanup:** Confirmed `Profile 5` was actively in use via `lsof` and cleared cached images and files (`~2.35 GB`), shrinking `Profile 5` from **2.8 GB down to 448 MB** while preserving saved passwords, extensions, and sessions.

**Result:** Available space on `/` increased from **5.5 GB to 16 GB** (`91%` used, `146 GB` used out of `170 GB`).

## Step by Step

### 1. Clean APT Cache and Unused Dependencies
Remove orphaned packages (such as old kernel headers) and cached installer files:
```bash
sudo apt autoremove --purge -y
sudo apt autoclean
sudo apt clean
```

### 2. Remove Old, Disabled Snap Revisions
Check Snap storage usage and remove older disabled Snap revisions kept on disk as backups:
```bash
du -h /var/lib/snapd/snaps
sudo bash -c 'snap list --all | awk "/disabled/{print \$1, \$3}" | while read snapname revision; do snap remove "$snapname" --revision="$revision"; done'
```

### 3. Shrink Systemd Journal Logs
Limit `systemd-journald` logs to a maximum of 100 MB:
```bash
sudo journalctl --vacuum-size=100M
```

### 4. Clear User Thumbnail Cache
Remove cached file manager thumbnails:
```bash
rm -rf ~/.cache/thumbnails/*
```

### 5. Identify the Largest Folders and Files in `/home`
List the top 20 largest directories and files sorted from largest to smallest:
```bash
du -ah ~ 2>/dev/null | sort -rh | head -n 20
```

### 6. Audit and Clean Active Browser Cache (`Chromium Profile 5`)
- Verify whether `Profile 5` is actively open and inspect its largest subdirectories (including hidden dot-folders):
```bash
lsof +D ~/snap/chromium/common/chromium/"Profile 5" 2>/dev/null | head -n 5
du -ah --max-depth=1 ~/snap/chromium/common/chromium/"Profile 5" 2>/dev/null | sort -rh | head -n 10
du -sh ~/snap/chromium/common/.cache/* 2>/dev/null
```
- Clear cached images and files safely inside Chromium (`Ctrl + Shift + Delete` -> **All time** -> select only **Cached images and files** -> **Delete data**).


- **If `Service Worker/CacheStorage` is still large:**  
Web apps (like Outlook, Teams, Google Drive, or NotebookLM) often store gigabytes of offline cache in `Service Worker`. While Chromium is completely closed (`killall chrome`), you can safely delete just the cache directories from the terminal without touching logins or bookmarks:
    
    ```bash
    rm -rf ~/snap/chromium/common/chromium/"Profile 5"/Cache/*
    rm -rf ~/snap/chromium/common/chromium/"Profile 5"/"Code Cache"/*
    rm -rf ~/snap/chromium/common/chromium/"Profile 5"/"Service Worker"/CacheStorage/*
    ```
-   **`~/snap/chromium/common/.cache`:** Stores temporary browser cache files (`Cache`, `Code Cache`, `GPUCache`) separately from your profile directory in Snap packages. Once Chromium is closed (`killall chrome`), deleting everything inside `~/snap/chromium/common/.cache/chromium` frees that space safely without touching any profile settings or logins: 
    
    bash
    
    ```
    rm -rf ~/snap/chromium/common/.cache/chromium/*
    ```
    
    Use code with caution.
    
    Copy code text to clipboard.
    

If you



### 7. Verify Available Disk Space
Confirm the updated free space on the root partition:
```bash
df -h /
```

### Optional Future Cleanup Targets
If additional space is needed later, consider these identified targets:
* **Empty Trash (`3.4 GB`):** `rm -rf ~/.local/share/Trash/*`
* **Archive or delete VirtualBox `.7z` backup (`4.0 GB`):** `~/VirtualBox VMs/Ubuntu 24.04.4/Ubuntu_24_04_4.7z`
* **Move or sparsify KVM Windows 10 VM (`50 GB`):** `~/virtual-machines-kvm-qemu/Windows10-21H1.qcow2`

## Links or References
* **Ubuntu Documentation — APT Package Management:** https://help.ubuntu.com/community/AptGet/Howto
* **Snapcraft Documentation — Managing Snap Revisions (`snap remove --revision`):** https://snapcraft.io/docs/keeping-snaps-up-to-date
* **systemd-journald Manual (`journalctl --vacuum-size`):** https://manpages.ubuntu.com/manpages/noble/en/man1/journalctl.1.html
* **GNU Coreutils Manual (`du`, `df`, `sort`):** https://www.gnu.org/software/coreutils/manual/coreutils.html
* **QEMU Disk Image Utility (`qemu-img convert`):** https://www.qemu.org/docs/master/tools/qemu-img.html
