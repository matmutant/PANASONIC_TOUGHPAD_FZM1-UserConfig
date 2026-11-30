# Panasonic FZ-M1 Mk3 Camera Investigation (Linux)

## Executive Summary

The absence of working cameras on the Panasonic FZ-M1 Mk3 is not caused by missing IPU3, CIO2, firmware, IMX135, or OV2740 support.

Investigation of:

- Panasonic ACPI tables
- Intel Windows camera drivers
- Linux `int3472-tps68470` driver
- Runtime kernel logs

shows that initialization fails much earlier during TPS68470 platform setup.

The Linux driver successfully detects and initializes the TPS68470 PMIC but aborts because no platform-specific `board_data` exists for the Panasonic FZ-M1.

As a result, the camera power, clock and GPIO infrastructure is never created, preventing camera sensors from registering.

---

# Current Linux Status

## Working

The following components initialize successfully:

```text
ipu3-imgu
ipu3-cio2
Intel IPU3 firmware
CSI2 receivers
Media controller framework
```

Media devices are created and visible.

## Not Working

No camera sensors appear in the media graph.

Missing entities:

```text
Sony IMX135
OmniVision OV2740
```

---

# ACPI Analysis

## Rear Camera

```asl
Device (CAM0)
{
    Name (_HID, "INT3471")
    Name (_CID, "INT3471")
    Name (_DDN, "IMX135-CRDG2")
}
```

## PMIC Dependency

```asl
Name (_DEP, Package ()
{
    PMIC
})
```

The camera device explicitly depends on PMIC initialization.

---

## Platform Identifier

ACPI exposes:

```asl
_DSM -> "13P2BAD33"
```

The same identifier appears in the Windows camera package:

```text
IMX135_13P2BAD33_SKY.cpf
IMX135_13P2BAD33_SKY.aiqb
IMX135_13P2BAD33_SKY_pipeCfg.bin
```

This strongly suggests that the camera module is platform-specific and not treated as a generic IMX135 sensor.

---

# Linux Failure Point

Kernel log:

```text
int3472-tps68470 i2c-INT3472:05:
TPS68470 REVID: 0x21

int3472-tps68470 i2c-INT3472:05:
No board-data found for this model
```

The PMIC is:

```text
Detected
Reachable via I²C
Successfully initialized
```

The failure occurs after PMIC detection.

---

# Root Cause Found In Linux Driver

File:

```text
drivers/platform/x86/intel/int3472/tps68470.c
```

Driver logic:

```c
board_data = int3472_tps68470_get_board_data(
                dev_name(&client->dev));

if (!board_data)
        return dev_err_probe(&client->dev,
                             -ENODATA,
                             "No board-data found for this model\n");
```

The probe aborts when no matching board description is found.

---

# How Board Data Is Selected

Linux uses a DMI lookup table in tps68470_board_data.c:

```c
static const struct dmi_system_id
int3472_tps68470_board_data_table[]
```

Supported systems:

```text
Microsoft Surface Go
Microsoft Surface Go 2
Microsoft Surface Go 3

Dell Latitude 5285
Dell Latitude 7212 Rugged Extreme Tablet

MSI Prestige AI+ series

Intel Nova Lake Client Platform
```

The Panasonic FZ-M1 does not appear in this table.

---

# Panasonic FZ-M1 DMI Information

```text
Manufacturer: Panasonic Corporation
Product Name: FZM1-3
Version: 003
```

Because no matching DMI entry exists:

```c
int3472_tps68470_get_board_data()
```

returns:

```c
NULL
```

which directly triggers:

```text
No board-data found for this model
```

---

# What Linux Cannot Create

When a valid board definition exists, Linux creates:

```c
cells[0].name = "tps68470-clk";
cells[1].name = "tps68470-regulator";
cells[2].name = "tps68470-gpio";
```

These devices provide:

```text
Camera clocks (MCLK)
Sensor regulators
GPIO control
Power sequencing
```

For the FZ-M1 these devices are never created.

---

# Consequences

Without:

```text
tps68470-clk
tps68470-regulator
tps68470-gpio
```

Linux cannot provide:

```text
MCLK
GPIO reset
GPIO power-down
Sensor power rails
```

Therefore:

```text
INT3471 remains blocked
```

which prevents:

```text
IMX135 registration
OV2740 registration
```

and explains why no sensors appear in the V4L2 media topology.

---

# Windows Driver Reverse Engineering

Intel Windows drivers contain dedicated platform classes:

```text
CrdGTiSensor
CrdG2TiSensor
SSCrdG2TiSensor

CrdG2TiClock
SSCrdG2TiClock

CrdG2TiGpio
```

as well as PMIC support classes:

```text
TPS68470Clock
TPS68470VoltageUF
TPS68470VoltageWF
```

This indicates that Windows handles the camera subsystem as a complete platform definition rather than as a standalone IMX135 sensor.

---

# TPS68470 Registers Identified

Reverse engineering of Intel Windows drivers identified several TPS68470 power-control registers.

## VoltageWF Profile

```text
VCM   -> register 0x44
VSIO  -> register 0x43 bit 1
VA    -> register 0x47 bit 0
VD    -> register 0x48 bit 0
```

## VoltageUF Profile

```text
VSIO  -> register 0x46 bit 0
```

Additional UF mappings likely exist for:

```text
VA
VD
VCM
```

but have not yet been fully mapped.

---

# Reconstructed Windows Architecture

```text
IMX135 (INT3471)
        |
        v
CrdG2TiSensor
        |
        +---------------------------+
        |                           |
        v                           v
TPS68470Clock                TPS68470Voltage*
        |                           |
        |                           +-- VA
        |                           +-- VD
        |                           +-- VSIO
        |                           +-- VCM
        |
        +-- EnablePLL()
        +-- SetHCLKAB()
        +-- StartClock()
```

This closely matches the Linux architecture:

```text
tps68470-clk
tps68470-regulator
tps68470-gpio
```

which never gets instantiated due to missing board data.

---

# Current Conclusion

Evidence collected from:

- ACPI
- Linux source code
- Windows drivers
- Runtime logs

all points to the same root cause.

The Panasonic FZ-M1 camera stack fails before IMX135 or OV2740 probing begins.

Linux successfully detects the TPS68470 PMIC but aborts because the system:

```text
Panasonic Corporation
FZM1-3
```

has no entry in:

```c
int3472_tps68470_board_data_table[]
```

As a consequence, Linux never creates:

```text
tps68470-clk
tps68470-regulator
tps68470-gpio
```

which prevents ACPI INT3471 camera devices from becoming operational.

---

# Most Likely Fix

A new platform definition will likely be required, similar to:

```c
static const struct int3472_tps68470_board_data
panasonic_fzm1_tps68470_board_data = {
    ...
};
```

along with a DMI entry:

```c
{
    .matches = {
        DMI_EXACT_MATCH(DMI_SYS_VENDOR,
                        "Panasonic Corporation"),
        DMI_EXACT_MATCH(DMI_PRODUCT_NAME,
                        "FZM1-3"),
    },
    .driver_data =
        (void *)&panasonic_fzm1_tps68470_board_data,
},
```

The remaining challenge is determining the correct:

```text
Clock consumers
GPIO mappings
G*IO lookup tables
Regulator platform data
```

required by the CRDG2 / 13P2BAD33 camera platform.


## Additional Evidence: i2c-INT3472:05 & INT3479 GPIO Device

The Panasonic ACPI tables expose an additional camera-related identifier:

```asl
Case (0x08)
{
    Return ("INT3479")
}
```

This is particularly interesting because the Linux TPS68470 support for the Dell Latitude 7212 uses:

```c
static struct gpiod_lookup_table dell_7212_int3479_gpios = {
    .dev_id = "i2c-INT3479:00",
    .table = {
        GPIO_LOOKUP("tps68470-gpio", 3, "reset",
                    GPIO_ACTIVE_LOW),
        GPIO_LOOKUP("tps68470-gpio", 4, "powerdown",
                    GPIO_ACTIVE_LOW),
    }
};
```

This suggests that the Panasonic FZ-M1 may use the same INT3479 GPIO helper device model as the Dell Latitude 7212.

Observed correspondence:

```text
Panasonic ACPI             Dell Linux board_data
------------------------------------------------
INT3472                    INT3472:05
INT3479                    INT3479:00
IMX135-CRDG2               Camera sensor
TPS68470 dependency        TPS68470 PMIC
```

This strengthens the hypothesis that the Dell Latitude 7212 TPS68470 board-data may be a useful starting point for a Panasonic FZ-M1 implementation.



## Applying other board data 
Dell 7212RE board data says 
```c
static const struct int3472_tps68470_board_data dell_7212_tps68470_board_data = {
	.dev_name = "i2c-INT3472:05",
	.tps68470_regulator_pdata = &dell_7212_tps68470_pdata,
	.n_gpiod_lookups = 1,
	.tps68470_gpio_lookup_tables = {
		&dell_7212_int3479_gpios,
	},
};
```

we could try :
```c
{
    .matches = {
        DMI_EXACT_MATCH(DMI_SYS_VENDOR,
                        "Panasonic Corporation"),
        DMI_EXACT_MATCH(DMI_PRODUCT_NAME,
                        "FZM1-3"),
    },
    .driver_data = (void *)&dell_7212_tps68470_board_data,
},
```

interestingly enough, a [similar approach](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2608.1/00819.html) has been done for 7320 detachable.

first things first, we need to patch the 6.12 kernel I use for my Debian install with  [modifications](https://github.com/torvalds/linux/commit/bca5cfbb694d66a1c482d0c347eee80f6afbc870#diff-81507e1ed134e815976be17eb402c455add90a759f19c56c49178606c1d43beb) made for the 7212 to work.


