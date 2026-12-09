---
layout: post
title: "write here the title!!!!"
categories: github virtualbox
---

## Problem: 

When you connect an exFAT drive is mounted as read-only in Windows 7; so you can't write in this drive.

## Solution:
To solve it, you can make use of Windows `Diskpart` and check the disk using `chkdsk` command.

### Step by step:

Step-by-step installation

1.  **Open your terminal** (press `Ctrl + Alt + T`).
2.  **Add the XtraDeb PPA** (which maintains up-to-date native `.deb` builds of Chromium for Ubuntu 24.04):
    
    ```bash
    sudo add-apt-repository ppa:xtradeb/apps -y
    ```

3.  **Update your APT package list**:
    
    ```bash
    sudo apt update
    ```
    
4.  **Install the native `chromium` package** (make sure to use `chromium`, not `chromium-browser`, which is Ubuntu's Snap redirect): 
    
    ```bash
    sudo apt install chromium -y
    ```

#### Optional extras & verification

-   **Language packs:** If you need localized menus, install `sudo apt install chromium-l10n`.
    
-   **Verify it's the APT build:** Run `which chromium` (it should return `/usr/bin/chromium`) or `apt policy chromium` to confirm it came from the `xtradeb` repository rather than `/snap/bin/chromium`.
    
-   **Running alongside Snap:** If you also have the Snap version installed, you will see two Chromium entries in your MATE Applications menu. From the terminal, `/usr/bin/chromium` launches the APT version, while `/snap/bin/chromium` launches the Snap version.

## Sources:

<https://www.diskpart.com/articles/exfat-windows-7-read-only-4125.html>  
<http://roblomtech.blogspot.com/2010/08/how-to-fix-exfat-drive-being-write.html>
