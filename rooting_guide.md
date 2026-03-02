# Step-by-Step Guide: Rooting Nothing Phone (2a) on Ubuntu

**Device Codename:** Pacman / Aerodactyl
**Latest Firmware:** Nothing OS 4.0+ (Android 16)
**Root Method:** Magisk via `init_boot.img` patching.

---

## 1. Install ADB & Fastboot on Ubuntu

On Ubuntu, the most reliable "official" way to ensure you have the latest binaries (required for newer devices) is directly from Google.

### Step 1.1: Download Google's Platform Tools
Open your terminal and run:

```bash
cd ~
wget https://dl.google.com/android/repository/platform-tools-latest-linux.zip
unzip platform-tools-latest-linux.zip
```

### Step 1.2: Add to Path
To use `adb` and `fastboot` from anywhere:
```bash
echo 'export PATH="$HOME/platform-tools:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Step 1.3: Configure Udev Rules (USB recognition)
This ensures Ubuntu recognizes your device and grants permissions without needing `sudo` every time.
```bash
sudo apt update
sudo apt install android-sdk-platform-tools-common
```
*Note: This package provides the standard udev rules for Android devices.*

---

## 2. Prepare the Device

1. Go to **Settings > About phone**.
2. Tap **Nothing OS** (Build Number section) 7 times until it says "You are now a developer".
3. Go to **Settings > System > Developer options**.
4. Enable **USB Debugging**.
5. Enable **OEM Unlocking**.

---

## 3. Unlock Bootloader (HIGH RISK: WIPES DATA)

> [!WARNING]
> This will factory reset your device. Ensure you have backed up everything.

### Step 3.1: Verify Connection
Connect your phone to your PC via USB.
```bash
adb devices
```
*Agree to the prompt on your phone screen if it's the first time.*

### Step 3.2: Reboot into Bootloader
```bash
adb reboot bootloader
```

### Step 3.3: Verify Fastboot
Once in the bootloader (Fastboot mode):
```bash
fastboot devices
```

### Step 3.4: Execute Unlock
```bash
fastboot flashing unlock
```
**ON DEVICE:** Use volume keys to select **"Unlock the bootloader"** and press Power to confirm.

### Step 3.5: Verify Unlocked Status
After the device reboots into bootloader (if it doesn't automatically, reboot it back manually):
```bash
fastboot getvar unlocked
```
*Expected Output:* `unlocked: yes`

---

## 4. Rooting with Magisk

Nothing Phone (2a) uses an `init_boot` partition because it's a MediaTek device launched with Android 14.

### Step 4.1: Obtain `init_boot.img`
1. Download the **exact** official firmware corresponding to your current build (e.g., Nothing OS 2.6.0).
2. If the firmware is a `payload.bin` within a ZIP, you will need a tool like `payload-dumper-go` to extract it:
   ```bash
   # Quick install for payload-dumper-go
   sudo apt install golang-go
   go install github.com/ssut/payload-dumper-go@latest
   ~/go/bin/payload-dumper-go -p init_boot payload.bin
   ```
3. Locate the extracted `init_boot.img`.

### Step 4.2: Patch via Magisk App
1. Install [Magisk Stable APK](https://github.com/topjohnwu/Magisk/releases) on your phone.
2. Transfer `init_boot.img` to your phone's storage.
3. Open Magisk, tap **Install > Select and Patch a File**.
4. Choose `init_boot.img`.
5. It will save `magisk_patched_vx_xxx.img` in your **Downloads** folder.
6. The patched file is stored in your project at: [firmware/magisk_patched-30700_tEdih.img](file:///home/fayez/Projects/android_root/firmware/magisk_patched-30700_tEdih.img).

### Step 4.3: Flash Patched Image
Reboot to bootloader again:
```bash
adb reboot bootloader
```

Flash to **both slots** to ensure stability:
```bash
fastboot flash init_boot firmware/magisk_patched-30700_tEdih.img
fastboot reboot
```

---

## 5. Recovery & Rollback

### Recovery Plan (Bootloop)
If the device doesn't boot:
1. Hold **Power + Volume Up** to force a reboot into Fastboot mode.
2. Flash the original, un-patched `init_boot.img`:
   ```bash
   fastboot flash init_boot firmware/init_boot.img
   fastboot reboot
   ```

### Rollback (Full Restore)
1. Download full stock firmware.
2. Use the `flash_all.sh` script (if provided in the firmware package) or flash partitions manually.
3. To relock:
   ```bash
   fastboot flashing lock
   ```
   *CAUTION: Never relock if you have a custom ROM or modified boot image installed, or you will hard-brick.*

---

## 6. Impacts and Maintenance

- **OTA Updates:** You will see updates but cannot install them normally. You must restore stock images (no wipe required), update, then re-patch.
- **Play Integrity:** Google Pay/Banking will fail by default.
- **Hide Root:** In Magisk Settings, enable **Zygisk**, then configure **DenyList** to include the apps you want to hide root from.

---

## 7. Post-Root Configuration (Hiding Root)

To use banking apps (Google Pay, etc.) and pass Play Integrity:

1.  **Zygisk:** Open Magisk Settings > Enable **Zygisk**. (Reboot required).
2.  **Hide Magisk App:** In Settings, tap **Hide the Magisk app** and give it a new name.
3.  **Shamiko Module:**
    - Download and install the [Shamiko Module](https://github.com/LSPosed/Shamiko/releases).
    - **DO NOT** enable "Enforce DenyList" (it conflicts with Shamiko).
    - Go to **Configure DenyList**, tap 3-dots > **Show system apps**.
    - Check all boxes for **Google Play Store**, **Google Play Services**, and your banking apps.
4.  **Play Integrity Fix:** Install the [Play Integrity Fix module](https://github.com/chiteroman/PlayIntegrityFix/releases) Zip in Magisk.

---

## 8. Passing DEVICE_INTEGRITY on Android 16 (TrickyStore)

Standard hiding is often blocked on Android 16. Use these modern modules:

### Step 8.1: Install Modern Modules
1.  **TrickyStore:** Download [TrickyStore](https://github.com/5917/TrickyStore/releases). Install in Magisk > Modules.
2.  **Play Integrity Fix (PIF):** Ensure you have the latest [v19+ by chiteroman](https://github.com/chiteroman/PlayIntegrityFix/releases).
3.  **ZygiskNext (Optional):** If Magisk Zygisk is detected, some users switch to [ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext).

### Step 8.2: Configuration
1.  **TrickyStore Setup:**
    - TrickyStore needs to know which apps to hide from.
    - Create/Edit `/data/adb/tricky_store/target.txt` on your phone (using a Root File Explorer) and add the package names (e.g., `com.google.android.gms`).
    - *Alternatively, use a manager app like "IntegrityBox" to configure it.*
2.  **Clear Data:** You MUST Clear Storage/Data for "Google Play Services" and "Google Play Store" and reboot.
3.  **Check:** Use YASNAC or Play Integrity API Checker.

---

## 9. Troubleshooting Device Detection

### If `adb devices` is empty:
1. **Check Shell Config:** If using Zsh, ensure PATH is in `~/.zshrc`.
2. **Specific MediaTek Rule:** Run:
   ```bash
   echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", ATTR{idProduct}=="2008", MODE="0666", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/80-nothing.rules
   sudo udevadm control --reload-rules
   sudo service udev restart
   ```
3. **USB Mode:** Change phone to "File Transfer" mode in notifications.

### If `fastboot devices` shows "no permissions":
1. **Apply the Full MediaTek Rule:** Run this to cover both Normal and Fastboot modes:
   ```bash
   echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", ATTR{idProduct}=="2008", MODE="0666", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/80-nothing.rules
   echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", ATTR{idProduct}=="201c", MODE="0666", GROUP="plugdev"' | sudo tee -a /etc/udev/rules.d/80-nothing.rules
   sudo udevadm control --reload-rules
   sudo service udev restart
   ```
2. **Verify:**
   ```bash
   fastboot devices
   ```
