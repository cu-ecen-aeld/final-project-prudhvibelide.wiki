# Overview

This is an overview of platform device drivers. 

**Note:** The code snippets provided are from the project [Password Authentication using Custom UART driver](https://github.com/cu-ecen-aeld/final-project-kamini2801/wiki/Project-Overview), where a custom UART driver was developed and tested.

## What are Platform Drivers?

A platform device is one that is hardwired on the board and hence not hot-pluggable. The driver for this device need not check for the presence of the device and can just go on and do what is required to enable the device to make it operational. If the device is not found, the driver is simply ignored.

Platform drivers are dedicated to such devices that are not based on conventional buses. For example, I2C devices or SPI devices are platform devices, but respectively rely on I2C or SPI buses not on the platform bus. Everything needs to be done manually with the platform driver. The platform driver must implement a `probe` function, called by the kernel when the module is inserted or when a device claims it.

## Developing Platform Drivers

When developing platform drivers, the main structure you have to fill is `struct platform_driver` as can be seen below. This structure represents a device on the platform. 
```
static struct platform_driver hw_plat_driver = {
    .driver = {
        .name = "serial",
        .owner = THIS_MODULE,
        .of_match_table = hw_match_table},
    .probe = hw_probe,
    .remove = hw_remove
};
```
The `of_match_table` member of the driver structure is of significance here. The `compatible` member of the `hw_match_table` (below) holds the string which is searched for by the kernel. At load time, the kernel calls the probe routine if it finds a match between the `compatible` field in the device tree (`dtsi `file) and an entry in the `of_match_table` provided by a given driver. Instructions on how to modify the `dtsi` file are described in the 'Applying the Hardware Patch' section below.

```
static struct of_device_id hw_match_table[] =
    {
        {
            .compatible = "serial",
        },
}; 
```
If there are multiple devices that match this driver, the probe routine will be called once for each. The probe routine contains the bulk of the configuration that defines the driver's functionality.

## Understanding the Probe Function

The probe function is called by the kernel for every matched device. It performs the housekeeping for initializing a device; allocate a structure for a suitable framework, allocate memory, map I/O memory, register interrupts, etc

We have added debug prints to our driver source code to trace the flow of data in the driver


## Device Registration

For regular character drivers, the device driver is introduced in the system by loading the kernel object using `insmod` or `modprobe` and only then registering the device (registering the device includes allocating it a region, assigning it major and minor numbers, etc ).

However, in the case of platform device drivers, the device registration is handled by `module_platform_driver()` function. The platform device gets registered as a misc device by default. Thus, simply running `insmod` or `modprobe` will complete the registration of the device.

## Applying the Hardware Patch

This is an example of applying the UART patch for platform device drivers to modify the `dtsi `file.

The original patch for the UART driver can be found [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/blob/hw-beaglebone-black-uart/base_external/patches/linux/0001-Added-UART-1-4-and-5-support-for-BeagleBone-Black.patch)  

Our modified patch file can be found [here](https://github.com/cu-ecen-aeld/final-project-sanishkharade/blob/master/base_external/patches/linux/0001-Added-UART-1-4-and-5-support-for-BeagleBone-Black.patch)  

The original patch file is meant to work for the default UART driver present in the Beaglebone Black. To make it work for our custom device driver we need to add the `compatible` member to the dtsi file. The kernel calls the `probe` routine if it finds a match between the `compatible` field in the device tree and an entry in the `of_match_table` provided by a given driver. 
 
Here is a generic explanation of the code in the UART patch  
`compatible = "serial"`         ->> This is used to identify a compatible device driver which gets matched [here](https://github.com/cu-ecen-aeld/final-project-kamini2801/blob/54138b4b6a84b97b435866263bd6b555a0d8ea18/aesd-uart-driver/main.c#L101) in the driver code  
`pinctrl-names = "default"`     ->> This is the name that corresponds to the pin control mode  
`pinctrl-0 = <&uart1_pins>`     ->> This binds the UART1 device to the pin control mode defined above  
`status = "okay"`               ->> Setting status to “okay” will enable the device  

Along with this addition, we have also modified the numbers in the file to adjust the changes we have made. This was possible since there were only minor changes in the file. However, to generate an entire patch file from scratch please use the git diff utility.  

# References
* Linux Device Drivers Development by John Madieu
* Reference [blog](https://alexrhodes.io/blog/post/22/)

---

# GPIO Platform Drivers on Raspberry Pi 4 (Extended Article)

This section is a step-by-step guide to writing a simple GPIO platform driver on Raspberry Pi 4 using device tree overlays and the modern GPIO descriptor API. I used Raspberry Pi 4 Broadcom SoC named **BCM2711**. In the device tree, the root node normally looks like:

```dts
/ {
    compatible = "brcm,bcm2711";
    ...
};
```

Here:

* `brcm` is the Broadcom vendor prefix.
* `bcm2711` is the chip used on Raspberry Pi 4.

When you write an overlay for Raspberry Pi 4, you use:

```dts
/ {
    compatible = "brcm,bcm2711";
};
```

This just tells the kernel and firmware: “This overlay is meant for boards with the BCM2711 SoC,” which effectively means “Raspberry Pi 4.” Future students can read `bcm2711` as “the official DT name for RPi4.”

---

### 1. The `/soc` Path Requirement on RPi4

On Raspberry Pi 4, your GPIO platform device must live under `/soc` in the device tree. If you put it at the root, your driver’s `probe()` will never be called.

Wrong (probe never called):

```dts
/ {
    compatible = "brcm,bcm2711";

    my_device: gpio-device {
        compatible = "gpio-device";
    };
};
```

Correct (probe called):

```dts
/ {
    compatible = "brcm,bcm2711";

    fragment@0 {
        target-path = "/soc";  /* RPi4 expects platform devices here */
        __overlay__ {
            my_device: gpio-device {
                compatible = "gpio-device";
            };
        };
    };
};
```

So, if your driver is not probing on Raspberry Pi 4, one of the first things to check is whether your overlay targets `/soc`.

---

### 2. Device Tree Overlay for GPIO Buttons

Create an overlay that describes your GPIO inputs. For example, two buttons on GPIO 17 and GPIO 27:

`gpio-input-overlay.dts`:

```dts
/dts-v1/;
/plugin/;

/ {
    compatible = "brcm,bcm2711";

    fragment@0 {
        target-path = "/soc";
        __overlay__ {
            gpio_input: gpio-input-device {
                compatible = "gpio-input-device";
                button1-gpios = <&gpio 17 GPIO_ACTIVE_LOW>;
                button2-gpios = <&gpio 27 GPIO_ACTIVE_LOW>;
            };
        };
    };
};
```

Build and install the overlay:

```bash
dtc -@ -I dts -O dtb \
    -o gpio-input-overlay.dtbo gpio-input-overlay.dts

sudo cp gpio-input-overlay.dtbo /boot/overlays/
```

Enable it in `/boot/config.txt`:

```text
dtoverlay=gpio-input-overlay
```

After reboot, the kernel sees a platform device node `gpio-input-device` under `/soc`, ready to be matched by your platform driver.

---

## 3. GPIO Platform Drivers on Raspberry Pi 

We''s discuss writing a simple GPIO platform driver on Raspberry Pi 4 using a device tree overlay and the GPIO descriptor API.

Raspberry Pi 4 uses the Broadcom SoC called BCM2711. In the device tree this chip is identified by the string `brcm,bcm2711`. When you write an overlay for Raspberry Pi 4, you normally start with:

```dts
/ {
    compatible = "brcm,bcm2711";
};
````

You can read `bcm2711` as “the DT name for Raspberry Pi 4.” You usually do not change it unless you move to a different board.

### GPIO Device Tree Overlay

On Raspberry Pi 4, the platform device node must live under `/soc` or the driver’s `probe()` will never be called.

Example overlay for one input on GPIO 17:

```dts
/dts-v1/;
/plugin/;

/ {
    compatible = "brcm,bcm2711";

    fragment@0 {
        target-path = "/soc";   /* RPi4 platform devices must be under /soc */
        __overlay__ {
            gpio_input: gpio-input-device {
                compatible = "gpio-input-device";
                input-gpios = <&gpio 17 GPIO_ACTIVE_LOW>;
            };
        };
    };
};
```

Next,Add your gpio-input-overlay.dts to your external tree _(for example under base_external/board/raspberrypi4-64/overlays/) _and set **BR2_LINUX_KERNEL_CUSTOM_DTS_PATH** to this path so Buildroot compiles the overlay during the kernel build. To modify config.txt, copy the default config_X.txt from **buildroot/board/raspberrypi/** to your **base_external** directory_ (e.g., base_external/configs/config.txt)_, commit it unmodified for tracking, then add **dtoverlay=gpio-input-overlay** to the file and commit the change. Use make menuconfig to set **BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE** to point to your custom config.txt path, then run a clean build or make rpi-firmware-rebuild. Your changes will be automatically applied to **output/images/rpi-firmware/config.txt**, making the overlay reproducible for all team members. After running make, the kernel will detect the platform device node gpio-input-device under /soc.

### GPIO Platform Driver Template

This is a template, not finished code. Replace names and add your own logic as needed. It shows the minimum pieces: probe, remove, match table, and interrupt handler.

```c
/*
 * gpio-input-template.c
 *
 * Template for a simple GPIO input platform driver on Raspberry Pi 4.
 * Change the compatible string if needed.
 * Change "input" to match your <name>-gpios property.
 * Add real handling inside gpio_input_isr().
 */

#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/gpio/consumer.h>
#include <linux/interrupt.h>

static struct gpio_desc *input_gpiod;
static int input_irq;

static irqreturn_t gpio_input_isr(int irq, void *dev_id)
{
    /* TODO: replace this with your own logic */
    pr_info("gpio-input: interrupt received\n");
    return IRQ_HANDLED;
}

static int gpio_input_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    int ret;

    /*
     * "input" must match the DT property name:
     *   input-gpios = <&gpio 17 GPIO_ACTIVE_LOW>;
     * so devm_gpiod_get(..., "input", ...) maps to input-gpios.
     */
    input_gpiod = devm_gpiod_get(dev, "input", GPIOD_IN);
    if (IS_ERR(input_gpiod)) {
        dev_err(dev, "Failed to get input GPIO\n");
        return PTR_ERR(input_gpiod);
    }

    input_irq = gpiod_to_irq(input_gpiod);
    if (input_irq < 0) {
        dev_err(dev, "Failed to get IRQ for input GPIO\n");
        return input_irq;
    }

    /*
     * For an active-low button with pull-up, falling edge is typical.
     * Adjust IRQF_TRIGGER_* flags to match your wiring and DT.
     */
    ret = devm_request_irq(dev,
                           input_irq,
                           gpio_input_isr,
                           IRQF_TRIGGER_FALLING,
                           "gpio-input",
                           NULL);
    if (ret) {
        dev_err(dev, "Failed to request IRQ\n");
        return ret;
    }

    dev_info(dev, "gpio-input: probe successful\n");
    return 0;
}

static int gpio_input_remove(struct platform_device *pdev)
{
    /* devm_* APIs handle cleanup automatically */
    return 0;
}

static const struct of_device_id gpio_input_of_match[] = {
    { .compatible = "gpio-input-device" },
    { /* sentinel */ }
};
MODULE_DEVICE_TABLE(of, gpio_input_of_match);

static struct platform_driver gpio_input_driver = {
    .probe  = gpio_input_probe,
    .remove = gpio_input_remove,
    .driver = {
        .name           = "gpio-input-template",
        .of_match_table = gpio_input_of_match,
    },
};

module_platform_driver(gpio_input_driver);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Template GPIO input platform driver");
```

### Mapping `<name>-gpios` to `devm_gpiod_get`

The important mapping to remember is that the string passed to `devm_gpiod_get(dev, "input", ...)` comes from the device tree property name without the `-gpios` suffix. For example, `input-gpios = <...>;` in the overlay must be accessed with `"input"` in the driver. If you rename the property, you must rename the string in the driver as well.

Once this module is built and installed, `modprobe gpio-input` should trigger `gpio_probe()` as long as the overlay is loaded and the `compatible` strings match.

---

### 4. GPIO Descriptor Naming (`*-gpios` → `"name"`)

The GPIO descriptor API uses the property name in the device tree to find the right line.

In the overlay:

```dts
button1-gpios = <&gpio 17 GPIO_ACTIVE_LOW>;
```

In the driver:

```c
button1_gpiod = devm_gpiod_get(dev, "button1", GPIOD_IN);
```

The `"button1"` passed to `devm_gpiod_get()` is simply the property name without the `-gpios` suffix. If you change the property name (for example to `play-button-gpios`), you must also change the string in the driver (`"play-button"`).

This is the key mapping future students must remember:
`<name>-gpios` in DTS ↔ `"name"` in `devm_gpiod_get()`.

---

### 5. Why Use `devm_*`?

`devm_*` APIs (device-managed) automatically free resources when:

* The probe function fails at any point.
* The module is unloaded and `remove()` is called.

For beginners this simplifies error handling a lot. In the example above, there is no `free_irq()` or `gpiod_put()` in `remove()`. That is intentional: `devm_gpiod_get()` and `devm_request_irq()` handle cleanup for you.

For a course project, the rule of thumb is simple: if a `devm_` version exists (GPIOs, IRQs, I/O memory, etc.), use that version.

---

### 6. Debug Checklist 

If the driver is not working, check these in order:

1. Confirm the overlay is loaded and your node exists under `/soc`:

   ```bash
   ls /sys/firmware/devicetree/base/soc/
   ```

2. Confirm the driver is registered:

   ```bash
   ls /sys/bus/platform/drivers/gpio-input/
   ```

3. Load the module and watch the log:

   ```bash
   sudo modprobe gpio-input
   dmesg | grep gpio-input
   ```

4. Press the button and check interrupts:

   ```bash
   cat /proc/interrupts | grep button
   ```

If `probe` is never called, it is usually a `compatible` mismatch or the node is not under `/soc`. If GPIO request fails, it is usually a naming mismatch between `*-gpios` and the string in `devm_gpiod_get()`.

---

For a more complete example with multiple buttons, rotary encoder, and a character device interface, see the full project repository:

* Driver: `br-external/package/music-gpio/src/music_input_driver.c`
* Overlay: `br-external/board/raspberrypi4-64/overlays/music-input.dts`
  in: [https://github.com/cu-ecen-aeld/final-project-prudhvibelide](https://github.com/cu-ecen-aeld/final-project-prudhvibelide)