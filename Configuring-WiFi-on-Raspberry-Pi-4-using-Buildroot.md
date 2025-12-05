Tested on: Buildroot 2024.02, Linux 6.6.78, Raspberry Pi 4 Model B

This is a practical checklist to get WiFi working on Raspberry Pi 4 with Buildroot. It assumes you already boot your own Buildroot image but `wlan0` does not show up.

---

## 1. The Issue 

On the Pi:

```bash
ip link
# only lo and eth0, no wlan0

modprobe brcmfmac
# modprobe: module brcmfmac not found in modules.dep
```

But the driver file exists:

```bash
ls /lib/modules/6.6.78-v8/kernel/drivers/net/wireless/broadcom/brcm80211/brcmfmac/
# brcmfmac.ko.xz is there
```

Almost always this is caused by some combination of:

1. Missing WiFi firmware in `/lib/firmware/brcm/`.
2. `depmod` not run for the target root filesystem.
3. Missing or incorrect Buildroot / kernel configuration.

---

## 2. Firmware: `/lib/firmware/brcm`

Pi 4 uses the BCM43455 chip. You need at least these files on the Pi:

```text
/lib/firmware/brcm/brcmfmac43455-sdio.bin
/lib/firmware/brcm/brcmfmac43455-sdio.txt
/lib/firmware/brcm/brcmfmac43455-sdio.clm_blob
```

Buildroot normally installs them into:

```text
output/target/lib/firmware/brcm/
```

If you update the SD card by hand and skip these files, the driver will fail to load firmware.

From your build machine, copy them to the SD card root filesystem partition (replace `/dev/sdX2` with your device):

```bash
sudo mount /dev/sdX2 /mnt/rootfs

sudo mkdir -p /mnt/rootfs/lib/firmware/brcm
sudo cp -r output/target/lib/firmware/brcm/* /mnt/rootfs/lib/firmware/brcm/

sudo umount /mnt/rootfs
```

After this, “Direct firmware load failed” errors in `dmesg` should disappear.

---

## 3. Module Dependencies: `depmod`

The `brcmfmac` module depends on `cfg80211` and `brcmutil`. `modprobe` reads these dependencies from:

```text
/lib/modules/<kernel_version>/modules.dep
```

If `modules.dep` is missing or outdated, you get:

```bash
modprobe brcmfmac
modprobe: module brcmfmac not found in modules.dep
```

even though `brcmfmac.ko.xz` exists.

Regenerate module dependencies on the SD card from the build machine:

```bash
sudo mount /dev/sdX2 /mnt/rootfs

KERNEL_VER=$(ls /mnt/rootfs/lib/modules/)
echo "$KERNEL_VER"   # e.g. 6.6.78-v8

sudo depmod -a -b /mnt/rootfs "$KERNEL_VER"

sudo umount /mnt/rootfs
```

After that, `modprobe brcmfmac` should pull in `cfg80211`, `brcmutil`, then `brcmfmac` automatically.

You can also run `depmod -a` directly on the Pi, but it is better to automate this from Buildroot.

---

## 4. Buildroot and Kernel Configuration

If firmware and `depmod` are both correct and WiFi still does not work, check configuration.

In Buildroot `menuconfig`:

```text
Target packages --->
    Hardware handling --->
        [*] rpi-firmware
```

This installs Raspberry Pi firmware, including WiFi firmware, into the target root filesystem.

In kernel configuration (`linux-menuconfig`):

```text
Device Drivers --->
    [*] Network device support --->
        [*] Wireless LAN --->
            <M> Broadcom FullMAC wireless cards support (BRCMFMAC)
                [*] SDIO bus interface support

Networking support --->
    [*] Wireless --->
        <M> cfg80211 - wireless configuration API
```

On Pi 4, WiFi uses SDIO. If SDIO support is disabled under `BRCMFMAC`, the module will build but never bind to the hardware.

---

## 5. Post-Build Script (Not Mandatory though)

Instead of manually copying firmware and running `depmod` each time, use a post-build script.

Create `board/raspberrypi4-64/post-build.sh`:

```bash
#!/bin/bash
set -e

TARGET_DIR=$1
KERNEL_VER=$(ls "${TARGET_DIR}/lib/modules/" | head -n1)

echo "=== WiFi Post-Build Setup ==="

if [ ! -d "${TARGET_DIR}/lib/firmware/brcm" ]; then
    echo "ERROR: WiFi firmware directory not found in target."
    echo "       Make sure BR2_PACKAGE_RPI_FIRMWARE is enabled."
    exit 1
fi

echo "Running depmod for kernel ${KERNEL_VER}..."
depmod -a -b "${TARGET_DIR}" "${KERNEL_VER}"

if [ ! -f "${TARGET_DIR}/lib/firmware/brcm/brcmfmac43455-sdio.bin" ]; then
    echo "WARNING: brcmfmac43455-sdio.bin not found in target."
fi

echo "WiFi setup complete."
```

Make it executable:

```bash
chmod +x board/raspberrypi4-64/post-build.sh
```

Enable it in Buildroot, either in your defconfig:

```text
BR2_ROOTFS_POST_BUILD_SCRIPT="board/raspberrypi4-64/post-build.sh"
```

or via `menuconfig`:

```text
System configuration --->
    Custom scripts to run before creating filesystem images
        (board/raspberrypi4-64/post-build.sh)
```

Then do a clean build:

```bash
make clean (Be cautious, use savedefconfig always)
make
```

From now on, each build will check firmware and run `depmod` automatically.

---

## 6. Testing WiFi on the Pi

After flashing and booting the new image:

1. Confirm firmware files:

   ```bash
   ls -lh /lib/firmware/brcm/brcmfmac43455*
   ```

2. See what `modprobe` would load:

   ```bash
   modprobe -D brcmfmac
   ```

   You should see `cfg80211`, `brcmutil`, then `brcmfmac`.

3. Load the driver:

   ```bash
   modprobe brcmfmac
   dmesg | grep brcmfmac
   ```

   You want to see messages like:

   ```text
   brcmfmac: brcmf_fw_alloc_request: using brcm/brcmfmac43455-sdio
   brcmfmac: Firmware: BCM4345/6 wl0: ...
   ```

4. Check that `wlan0` exists:

   ```bash
   ip link show wlan0
   ```

If `wlan0` shows up, the kernel driver and firmware side are working.

---

## 7. Bringing `wlan0` Up and Getting an IP

Once `wlan0` exists:

1. Bring the interface up:

   ```bash
   ip link set wlan0 up
   ip a
   ```

   `wlan0` should show `state UP`. If it does not, fix driver/firmware first.

2. Get an IPv4 address via DHCP.

   With `udhcpc`:

   ```bash
   udhcpc -i wlan0
   ```

   With `dhcpcd`:

   ```bash
   dhcpcd wlan0
   ```

   Then verify:

   ```bash
   ip a
   ```

   `wlan0` should have an IPv4 address.

3. Test DNS and connectivity:

   ```bash
   ping -c 3 google.com
   ```

If DHCP works but DNS or routing is broken, the problem is in network configuration, not the WiFi driver.

---

## 8. Common Error Patterns

### 8.1 `module ... not found in modules.dep`

```bash
modprobe brcmfmac
modprobe: module brcmfmac not found in modules.dep
```

Fix by running `depmod` for the correct kernel version.

On the Pi:

```bash
depmod -a
```

Or from the build machine on the SD card:

```bash
sudo mount /dev/sdX2 /mnt/rootfs
sudo depmod -a -b /mnt/rootfs 6.6.78-v8
sudo umount /mnt/rootfs
```

Use your actual kernel version instead of `6.6.78-v8`.

---

### 8.2 `Direct firmware load failed with error -2`

In `dmesg`:

```text
brcmfmac: Direct firmware load for brcm/brcmfmac43455-sdio.bin failed with error -2
```

The firmware file is missing on the target. Copy it from:

```text
output/target/lib/firmware/brcm/
```

to:

```text
/lib/firmware/brcm/
```

on the SD card, or fix your post-build script.

---

### 8.3 `Unknown symbol cfg80211_*`

In `dmesg`:

```text
brcmfmac: Unknown symbol cfg80211_register_netdevice
```

Module dependency information is wrong or `cfg80211` is not properly enabled. Run `depmod -a` and confirm `cfg80211` is built and installed.

---

### 8.4 `wlan0` exists but cannot connect

If `wlan0` is present but scan/connect fails, the kernel side is probably fine. Usually `wpa_supplicant` is missing or not built with the right backend.

In Buildroot `menuconfig`:

```text
Target packages --->
    Networking applications --->
        [*] wpa_supplicant
            [*] Enable nl80211 support
```

Rebuild, update the root filesystem, and configure `wpa_supplicant` for your network.

---

## 9. Build Workflow Suggestions

When you change kernel configuration, do a full rebuild and reflash:

```bash
make clean
make
sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M status=progress
sync
```

When you only change your own application package:

```bash
make <your-package>-rebuild
make
# copy only updated files to SD card if you know what you are doing
```

When you change kernel modules but not everything:

```bash
make linux-rebuild
make

sudo mount /dev/sdX2 /mnt/rootfs
sudo cp -r output/target/lib/modules/* /mnt/rootfs/lib/modules/
sudo depmod -a -b /mnt/rootfs 6.6.78-v8
sudo umount /mnt/rootfs
```

Again, use your actual kernel version instead of `6.6.78-v8`.

---

## 10. Quick Checklist Before Asking for Help

1. `BR2_PACKAGE_RPI_FIRMWARE=y` in Buildroot.
2. `CONFIG_BRCMFMAC=m` and `CONFIG_BRCMFMAC_SDIO=y` in the kernel.
3. Firmware files exist in `output/target/lib/firmware/brcm/`.
4. Same firmware files exist on the Pi in `/lib/firmware/brcm/`.
5. `/lib/modules/<version>/modules.dep` exists and is non-empty on the Pi.
6. `modprobe -D brcmfmac` lists `cfg80211`, `brcmutil`, and `brcmfmac`.
7. `dmesg | grep brcmfmac` shows clear errors if something is wrong.
8. If `wlan0` exists: `ip link set wlan0 up`, run DHCP on `wlan0`, then `ping -c 3 google.com`.

If it still fails, save `dmesg` output and your relevant configs and share those when asking for help.
