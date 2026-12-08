# Ubuntu 24.04 LTS Post-Install Optimization Guide
**Hardware:** Dell OptiPlex 7060 SFF | Intel 8th Gen Core (UHD 630) | 32GB DDR4 RAM | Dual 1920x1200 Monitors

---

## 1. Display & Graphics Configuration
* **Physical Connections:** Connect both 1920x1200 monitors to the two native **DisplayPort 1.2** ports on the rear motherboard panel (avoid the optional HDMI 1.4 port, which caps at 1920x1080).
* **BIOS Setting:** Press `F2` at boot, navigate to **Video**, and ensure **Multi-Display** is enabled.
* **Verify Wayland Session:** Ubuntu 24.04 defaults to Wayland on Intel graphics for tear-free dual-monitor rendering. Confirm via terminal:
  ```bash
  echo $XDG_SESSION_TYPE
  # Expected output: wayland
  ```
* **Install Intel VA-API Drivers:** Enable Quick Sync hardware video decoding for H.264, HEVC, and VP9:
  ```bash
  sudo apt update && sudo apt install intel-media-va-driver-non-free vainfo
  vainfo
  ```

---

## 2. Browser Hardware Video Acceleration (VA-API)

### Mozilla Firefox (Snap / Default)
1. Open Firefox, go to `about:config`, and accept the warning.
2. Set the following flags to **`true`**:
   * `media.ffmpeg.vaapi.enabled` = `true`
   * `media.hardware-video-decoding.force-enabled` = `true`
3. *(Recommended for 8th Gen Intel)* Disable software-decoded AV1 so sites serve hardware-accelerated VP9/H.264:
   * `media.av1.enabled` = `false`
4. Restart Firefox and verify under `about:support` → **Media** → **Codec Support Information**.

### Google Chrome (`.deb` Package)
1. Create or edit `~/.config/chrome-flags.conf`:
   ```bash
   nano ~/.config/chrome-flags.conf
   ```
2. Add the following flags:
   ```text
   --enable-features=VaapiVideoDecodeLinuxGL,VaapiVideoDecoder,VaapiIgnoreDriverChecks
   --ignore-gpu-blocklist
   --use-gl=angle
   --use-angle=gl
   ```
3. *(Optional)* Install the **enhanced-h264ify** extension and check **Block AV1**.
4. Fully close and relaunch Chrome. Verify at `chrome://gpu` (*Video Decode: Hardware accelerated*).

### Live GPU Verification (Optional)
```bash
sudo apt install intel-gpu-tools
sudo intel_gpu_top
# Play a 1080p/4K video and confirm the "Video" engine bar rises above 0%
```

---

## 3. CPU & Power Management
* **Set Performance Power Profile:** Prevent laptop-style throttling on your desktop CPU:
  ```bash
  powerprofilesctl set performance
  ```
  *(Alternatively, select **Performance** in GNOME's top-right system menu.)*

---

## 4. Memory Optimization (32GB RAM + ZRAM)

### Configure ZRAM (8GB Compressed RAM Swap)
1. Install the ZRAM generator:
   ```bash
   sudo apt update && sudo apt install systemd-zram-generator
   ```
2. Create `/etc/systemd/zram-generator.conf`:
   ```bash
   sudo nano /etc/systemd/zram-generator.conf
   ```
3. Add the following configuration:
   ```ini
   [zram0]
   zram-size = min(ram / 4, 8192)
   compression-algorithm = zstd
   swap-priority = 100
   ```
4. Activate and verify:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl start /dev/zram0
   zramctl
   swapon --show
   ```

### Tune Kernel Swappiness & Cache Pressure
1. Create `/etc/sysctl.d/99-memory-tuning.conf`:
   ```bash
   sudo nano /etc/sysctl.d/99-memory-tuning.conf
   ```
2. Add the following parameters:
   ```ini
   vm.swappiness = 10
   vm.vfs_cache_pressure = 50
   ```
3. Apply changes immediately:
   ```bash
   sudo sysctl --system
   ```
