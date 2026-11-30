# Fixing Windows 10 Display Scaling in Virtual Machine Manager (`virt-manager`)

## Problem
When running a Windows 10 virtual machine inside Virtual Machine Manager (`virt-manager`) on Ubuntu MATE 24.04, the guest display occupies only a small portion of the viewer window and fails to scale automatically when the window is resized or maximized.

## Solution
Windows 10 lacks the native virtual graphics drivers and guest agent required to dynamically communicate window size changes back to the Linux host. Installing the **SPICE Guest Tools** inside the Windows 10 guest provides the necessary display drivers (QXL/Virtio) and the SPICE `vdagent` service, allowing `virt-manager` to automatically adjust the guest resolution to match the viewer window.

## Steps for solution

### 1. Install SPICE Guest Tools in Windows 10
1. Open a web browser inside the **Windows 10 virtual machine**.
2. Navigate to the official SPICE download page (`https://www.spice-space.org/download.html`).
3. Scroll to the **Windows binaries** section and download **`spice-guest-tools-latest.exe`**.
4. Run the installer, follow the on-screen prompts to install all drivers, and **reboot Windows 10**.

### 2. Enable Auto-Resize in Virtual Machine Manager
1. In the top menu bar of the `virt-manager` VM window, select **View** > **Scale Display**.
2. Check **Auto resize VM with window**.
3. Maximize the `virt-manager` window or enter fullscreen mode (`F11`); Windows 10 will automatically adjust its resolution to fill the screen.

### 3. Verify Virtual Video Hardware (Troubleshooting)
If the display still does not resize after rebooting:
1. Shut down the Windows 10 VM completely.
2. In `virt-manager`, click the **Show virtual hardware details** icon (info/light bulb icon) on the toolbar.
3. Select **Video** in the left hardware list.
4. Change the **Model** dropdown to **QXL** (or **Virtio**) and click **Apply**.
5. Start the Windows 10 VM again.

## Links or references

AI used: this solution was generated with Google AI.

* **SPICE Official Downloads (Windows Guest Tools):** https://www.spice-space.org/download.html
* **Virtual Machine Manager Official Documentation:** https://virt-manager.org/
* **Ubuntu KVM / Virt-Manager Setup Guide:** https://ubuntu.com/server/docs/virtualization-virt-tools
