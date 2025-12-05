````markdown
# Raspberry Pi 4 WiFi on Buildroot

Tested on: Buildroot 2024.02, Linux 6.6.78, Raspberry Pi 4 Model B  

This page is for AESD students using Raspberry Pi 4 with Buildroot who want WiFi and run into problems. The goal is to save you a few days of guessing.

---

## 1. What Usually Goes Wrong

Typical situation:

```bash
ip link
# only lo and eth0, no wlan0

modprobe brcmfmac
# modprobe: module brcmfmac not found in modules.dep

ls /lib/modules/6.6.78-v8/kernel/drivers/net/wireless/broadcom/brcm80211/brcmfmac/
# brcmfmac.ko.xz is there
````

So the driver file is on disk, but the kernel does not load it and `wlan0` never appears.

Most of the time there are three causes together:

1. WiFi firmware files are missing on the root filesystem.
2. `depmod` was not run, so module dependencies are not recorded.
3. Buildroot or kernel configuration is missing required options.

The rest of this page walks through how to fix each one.

---

## 2. Problem 1 – Missing Firmware

The Pi 4 uses the BCM43455 WiFi chip. It needs firmware files under:

```text
/lib/firmware/brcm/
```

You should see files like:

```text
brcmfmac43455-sdio.bin
brcmfmac43455-sdio.txt
brcmfmac43455-sdio.clm_blob
```

Buildroot normally installs them into:

```text
output/target/lib/firmware/brcm/
```

If you only do partial SD card updates (copying some files instead of flashing the full image), these firmware files may not reach the Pi.

From your build machine you can copy them manually:

```bash
# use the correct device for your rootfs partition
sudo mount /dev/sdX2 /mnt/rootfs

sudo mkdir -p /mnt/rootfs/lib/firmware/brcm
sudo cp -r output/target/lib/firmware/brcm/* /mnt/rootfs/lib/firmware/brcm/

sudo umount /mnt/rootfs
```

After this, firmware-related errors like “Direct firmware load failed” should stop.

---

## 3. Problem 2 – depmod Not Run

The `brcmfmac` module depends on `cfg80211` and `brcmutil`.
`modprobe` learns these dependencies from:

```text
/lib/modules/<kernel_version>/modules.dep
```

If `modules.dep` is missing or stale, you see:

```text
module brcmfmac not found in modules.dep
```

even though `brcmfmac.ko.xz` exists on disk.

You can generate the module dependency files for the SD card from your build machine:

```bash
sudo mount /dev/sdX2 /mnt/rootfs

KERNEL_VER=$(ls /mnt/rootfs/lib/modules/)
echo "${KERNEL_VER}"   # example: 6.6.78-v8

sudo depmod -a -b /mnt/rootfs "${KERNEL_VER}"

sudo umount /mnt/rootfs
```

After that, `modprobe brcmfmac` should automatically load `cfg80211`, `brcmutil`, and then `brcmfmac` in the right order.

You can also run `depmod -a` directly on the Pi, but it is better to have Buildroot handle it for you.

---

## 4. Problem 3 – Buildroot and Kernel Config

If firmware is present and `depmod` has been run, and WiFi still does not work, check the configs.

In Buildroot `menuconfig`:

```text
Target packages --->
    Hardware handling --->
        [*] rpi-firmware
```

This makes sure Raspberry Pi firmware, including WiFi firmware, is installed in the target root filesystem.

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

On the Pi 4, WiFi uses SDIO, not PCIe. If SDIO support is off under the Broadcom driver, the module will build but never bind to the hardware.

---

## 5. Post-Build Script (Recommended)

Doing manual firmware copies and `depmod` after every build gets old. Buildroot lets you run a script after preparing the root filesystem and before creating images. Use that to:

* Make sure the firmware directory exists.
* Run `depmod` on the target root filesystem.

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

Tell Buildroot to use it. Either add this to your defconfig:

```text
BR2_ROOTFS_POST_BUILD_SCRIPT="board/raspberrypi4-64/post-build.sh"
```

or set it in `menuconfig`:

```text
System configuration --->
    Custom scripts to run before creating filesystem images
        (board/raspberrypi4-64/post-build.sh)
```

Then rebuild:

```bash
make clean
make
```

Now, for every build, firmware is checked and `depmod` is run automatically.

---

## 6. Testing WiFi on the Pi

After booting the new image on the Pi, you can do a quick check.

First, check if firmware files are present:

```bash
ls -lh /lib/firmware/brcm/brcmfmac43455*
```

You should at least see `.bin` and `.txt`.

Next, check what `modprobe` would load for `brcmfmac`:

```bash
modprobe -D brcmfmac
```

You want to see `cfg80211`, `brcmutil`, and then `brcmfmac` in that order.

Now load the driver:

```bash
modprobe brcmfmac
```

Look at kernel messages:

```bash
dmesg | grep brcmfmac
```

You want lines similar to:

```text
brcmfmac: brcmf_fw_alloc_request: using brcm/brcmfmac43455-sdio
brcmfmac: Firmware: BCM4345/6 wl0: Oct 23 2017 version 7.45.154 ...
```

Finally, check if `wlan0` exists:

```bash
ip link show wlan0
```

If `wlan0` shows up, the driver and firmware side is in good shape.

---

## 7. IPv4, DHCP, and wlan0 Manual Bring-Up

Once `wlan0` appears, you can do a simple network-level test before writing any scripts or services.

### 7.1 Bring `wlan0` up

```bash
ip link set wlan0 up
ip a
```

After this, `wlan0` should show `state UP` in the `ip a` output.
If `wlan0` is missing or still `DOWN`, you still have a driver or firmware problem and should fix that first.

### 7.2 Get an IPv4 address with DHCP

If you use `udhcpc`:

```bash
udhcpc -i wlan0
```

If you use `dhcpcd`:

```bash
dhcpcd wlan0
```

Then run:

```bash
ip a
```

and check that `wlan0` has an IPv4 address. If it does, DHCP is working.

### 7.3 Test DNS and internet

With an IP address assigned, try:

```bash
ping -c 3 google.com
```

If this works, routing and DNS are fine and the Pi has internet access over WiFi.
If DHCP worked but ping fails, the problem is usually DNS settings or the default gateway, not the WiFi driver.

---

## 8. Common Errors

### 8.1 `module not found in modules.dep`

Error:

```bash
modprobe brcmfmac
modprobe: module brcmfmac not found in modules.dep
```

Run `depmod` on the Pi:

```bash
depmod -a
```

or on the SD card from your build machine:

```bash
sudo mount /dev/sdX2 /mnt/rootfs
sudo depmod -a -b /mnt/rootfs 6.6.78-v8
sudo umount /mnt/rootfs
```

Replace `6.6.78-v8` with the kernel version you actually have.

---

### 8.2 `Direct firmware load failed with error -2`

In `dmesg`:

```text
brcmfmac: Direct firmware load for brcm/brcmfmac43455-sdio.bin failed with error -2
```

This means the firmware file is missing from the target.
Copy it from `output/target/lib/firmware/brcm/` to `/lib/firmware/brcm/` on the SD card or fix your post-build script.

---

### 8.3 `Unknown symbol cfg80211_*`

In `dmesg`:

```text
brcmfmac: Unknown symbol cfg80211_register_netdevice
```

Usually this means the module dependency information is wrong or missing.
Run `depmod -a` or let the post-build script handle it, and make sure `cfg80211` is enabled in the kernel config.

---

### 8.4 `wlan0` exists but WiFi does not connect

If `wlan0` exists but scan or connect fails, the kernel side is probably fine.
Most often, `wpa_supplicant` is missing or built without the right backend.

In Buildroot `menuconfig`:

```text
Target packages --->
    Networking applications --->
        [*] wpa_supplicant
            [*] Enable nl80211 support
```

Rebuild, update the root filesystem, then configure `wpa_supplicant` for your network.

---

## 9. Suggested Build Workflow

When you change kernel configuration, do a full build and reflash:

```bash
make clean
make
sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M status=progress
sync
```

When you change only your own application package:

```bash
make <your-package>-rebuild
make
# copy only the updated files to the SD card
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

Use the kernel version you actually built instead of `6.6.78-v8`.

---

## 10. Do You Really Need WiFi?

For many AESD projects, Ethernet is enough. It is simpler and much easier to debug.
WiFi adds several extra pieces: kernel driver, firmware, DHCP, `wpa_supplicant`, access point issues, and so on.

If you are short on time, get everything working over Ethernet first.
Treat WiFi as a stretch goal unless your project really needs wireless access.

---

## 11. Checklist Before Asking for Help

Go through this list in order:

1. Check that `BR2_PACKAGE_RPI_FIRMWARE=y` in Buildroot.
2. Check that `CONFIG_BRCMFMAC=m` and `CONFIG_BRCMFMAC_SDIO=y` are enabled in the kernel.
3. Check that firmware files exist in `output/target/lib/firmware/brcm/` after a Buildroot build.
4. Check that the same files exist on the Pi in `/lib/firmware/brcm/`.
5. Check that `/lib/modules/<version>/modules.dep` exists and is not empty.
6. Run `modprobe -D brcmfmac` and see if it lists `cfg80211`, `brcmutil`, and `brcmfmac`.
7. Run `dmesg | grep brcmfmac` and read the errors instead of guessing.
8. If `wlan0` exists, run `ip link set wlan0 up`, then `udhcpc -i wlan0` and `ping -c 3 google.com`.

If you still cannot solve it, save your `dmesg` output and config snippets and include them when you ask for help. That makes it much easier for someone else to spot what is missing.

```
```
