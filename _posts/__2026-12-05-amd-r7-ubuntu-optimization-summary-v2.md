# AMD Radeon R7 200 Series Optimization on Ubuntu MATE 24.04

## Hardware & System Profile
- **PC Model:** Dell OptiPlex 9020
- **Dedicated GPU:** AMD Radeon R7 200 Series / R7 240 (`Oland` / GCN 1.0, Device ID `0x6611`, 2GB VRAM)
- **Integrated GPU:** Intel HD Graphics 4600 (`Haswell GT2`, Device ID `0x0412`)
- **Displays:** Dual Dell 24-inch monitors (`1920x1200`, 16:10 aspect ratio)
- **Operating System:** Ubuntu 24.04 LTS / Ubuntu MATE 24.04 LTS (Kernel `6.8.0-151-generic`, Mesa `25.2.8`)

---

## Problem
1. **High CPU Usage During Video Playback:** Modern streaming platforms (such as YouTube) default to VP9 and AV1 video codecs even at 1080p. Because the AMD Radeon R7 200 series uses the older GCN 1.0 (`Oland`) architecture, it lacks hardware decoding for VP9 and AV1, forcing the CPU to decode video via software.
2. **Browser Hardware Acceleration Disabled:** Both Chromium and Firefox on Linux disable VA-API hardware video decoding by default on legacy GPUs, resulting in software fallback (`Dav1dVideoDecoder` / CPU decoding) even when playing supported H.264 streams.
3. **Legacy Kernel Driver & Missing Vulkan Support:** Ubuntu loads the legacy `radeon` kernel driver by default for GCN 1.0 cards instead of the modern `amdgpu` driver, limiting OpenGL performance and disabling Vulkan (`radv`) support.
4. **Desktop Compositing & Integrated GPU Overhead:** Without OpenGL desktop compositing, scrolling and video playback can suffer from screen tearing. Additionally, leaving the Intel HD Graphics 4600 active reserves system RAM and triggers Haswell Vulkan warnings.

---

## Solution
1. **Enforce H.264 Streaming & Enable Browser VA-API:** Restrict streaming codecs to H.264 using the `enhanced-h264ify` extension and enable hardware video decoding flags in both Chromium and Firefox to offload video decoding to the GPU's Unified Video Decoder (UVD) via VA-API.
2. **Migrate to the `amdgpu` Kernel Driver:** Pass Southern Islands (`si`) kernel parameters in GRUB to switch from `radeon` to `amdgpu`, unlocking Mesa `radv` Vulkan 1.3 support and improved graphics performance.
3. **Enable OpenGL Compositing & Disable Unused Integrated Graphics:** Configure Ubuntu MATE to use `Marco (picom: GLX)` for tear-free hardware compositing and disable Intel Multi-Display in the Dell OptiPlex 9020 BIOS so the system relies exclusively on the discrete AMD GPU.

---

## Step-by-Step Configuration

### 1. Switch Kernel Driver from `radeon` to `amdgpu` & Enable Vulkan
1. Edit the GRUB configuration file:
   ```bash
   sudo nano /etc/default/grub
   ```
2. Update `GRUB_CMDLINE_LINUX_DEFAULT` to disable `radeon` Southern Islands (`si`) support and enable `amdgpu`:
   ```text
   GRUB_CMDLINE_LINUX_DEFAULT="quiet splash radeon.si_support=0 amdgpu.si_support=1"
   ```
3. Apply the GRUB changes and reboot:
   ```bash
   sudo update-grub && sudo reboot
   ```
4. Verify the active driver and install Vulkan drivers and diagnostic tools:
   ```bash
   lspci -k | grep -EA3 'VGA|3D'
   sudo apt update && sudo apt install mesa-vulkan-drivers vulkan-tools -y
   vulkaninfo --summary
   ```
   - **Confirmed Result:** `Kernel driver in use: amdgpu` and `GPU0: AMD Radeon R7 200 Series (RADV OLAND)` running Vulkan `1.3.318`.

### 2. Verify VA-API Hardware Decoding Capabilities
1. Install `vainfo` and `radeontop`:
   ```bash
   sudo apt update && sudo apt install vainfo radeontop -y
   ```
2. Check supported hardware decoding profiles:
   ```bash
   vainfo
   ```
   - **Confirmed Result:** `radeonsi_drv_video.so` initialized cleanly (`VA-API version 1.20`), confirming hardware decoding (`VAEntrypointVLD`) for `VAProfileH264ConstrainedBaseline`, `VAProfileH264Main`, and `VAProfileH264High`.

### 3. Configure Chromium for Hardware Video Acceleration
1. Install the **enhanced-h264ify** extension and block **VP8**, **VP9**, and **AV1** so YouTube serves H.264 video (ideal for `1920x1200` monitors at `1080p`).
2. Open `chrome://flags`, set **Override software rendering list** (and **Hardware-accelerated video decode** if listed) to **Enabled**, and click **Relaunch**.
3. Verify during playback via **DevTools (`Ctrl + Shift + I`) > More tools > Media**:
   - **Confirmed Result:** Video Decoder uses `VaapiVideoDecoder` with `Hardware decoder: true` (Audio Decoder remaining `false` for `OpusAudioDecoder` is normal).

### 4. Configure Firefox for Hardware Video Acceleration
1. Install the **enhanced-h264ify** add-on and block **VP8**, **VP9**, and **AV1**.
2. Check `about:support` under **Media** to verify `H264_HW_DECODE` is marked `available`. *(If needed, set `media.ffmpeg.vaapi.enabled` to `true` in `about:config`).*
3. Verify active hardware frame decoding from the terminal:
   ```bash
   MOZ_LOG="FFmpegVideo:5" firefox 2>&1 | grep -iE "va-api|vaapi|sw video|hw|init"
   ```
   - **Confirmed Result:** Logs output `[RDD ...: MediaPDecoder]: D/FFmpegVideo FFMPEG: VA-API frame pts=...`, confirming active GPU video decoding.

### 5. Optimize Ubuntu MATE Desktop Compositing
1. Open **MATE Tweak** (`mate-tweak`) and navigate to **Windows**.
2. Set the **Window manager** to **`Marco (picom: GLX)`** to enable OpenGL hardware-accelerated compositing and eliminate screen tearing during video playback and scrolling without bogging down your system.

Recommended setup: 

-   **`Marco (picom: GLX)` (Recommended):** Offloads desktop compositing directly to your AMD GPU via OpenGL. It gives you the smoothest animations and prevents horizontal screen tearing in Firefox and Chromium. _(Note: `picom` is the modern replacement for `Compton`)._ 
-   **`Marco (built-in: Xpresent)` (Second best):** Uses MATE's native lightweight VSync mechanism. Stick with this one if you ever notice any visual glitches with `picom: GLX`, as it is very stable and low-overhead.

### 6. Disable Integrated Intel Graphics in Dell OptiPlex 9020 BIOS
1. Reboot the PC and press **`F2`** repeatedly at the Dell logo to enter BIOS setup.
2. Expand **Video** in the left sidebar and select **Multi-Display**.
3. Uncheck **Enable Multi-Display** (and ensure **Primary Display** is set to **Auto** or the discrete video slot).
4. Click **Apply** and **Exit** to reboot, freeing reserved system RAM and removing Haswell Vulkan warnings.

---

## Links & References
- **enhanced-h264ify (Chrome Web Store):** https://chromewebstore.google.com/detail/enhanced-h264ify/omkfmpieigblcllmkgbflkikinpkodlk
- **enhanced-h264ify (Firefox Add-ons):** https://addons.mozilla.org/en-US/firefox/addon/enhanced-h264ify/
- **ArchWiki — AMDGPU (Enabling Southern Islands / GCN 1.0 Support):** https://wiki.archlinux.org/title/AMDGPU#Enable_Southern_Islands_(SI)_and_Sea_Islands_(CIK)_support
- **ArchWiki — Hardware Video Acceleration (VA-API):** https://wiki.archlinux.org/title/Hardware_video_acceleration
- **Firefox Hardware Video Acceleration Guide:** https://wiki.archlinux.org/title/Firefox#Hardware_video_acceleration
