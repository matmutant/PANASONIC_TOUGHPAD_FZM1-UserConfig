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

Current evidence strongly suggests that the failure occurs before IMX135 probing.

### Windows drivers contain multiple TPS68470 platform-specific implementations

- CrdGTiSensor
- CrdG2TiSensor
- SSCrdG2TiSensor

providing:

- GPIO handling
- MCLK generation
- I²C daisy-chain configuration
- voltage rail control
- sensor power sequencing

### Panasonic ACPI tables expose:

- INT3471 (IMX135 sensor)
- INT3472 (TPS68470 PMIC)
- module identifier "13P2BAD33"
- six camera-related I²C devices

### Linux successfully detects the TPS68470 PMIC but aborts initialization

  ==>  No board-data found for this model

The absence of IMX135 and OV2740 entities in the media graph indicates that sensor power-up and board-specific initialization never complete.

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
checking ACPI tables : 
```sudo cat /sys/firmware/acpi/tables/DSDT > dsdt.bin``` then ```iasl -d dsdt.bin```  
contains the following regarding cameras : 

## IMX135-CRDG2 is the 13Mpx CMOS Sony IMX135 rear camera
<details>
  <summary>CAM0: IMX135</summary>
        
```
    Scope (_SB.PCI0.I2C2)
    {
        Device (CAM0)
        {
            Name (_ADR, Zero)  // _ADR: Address
            Name (_HID, "INT3471")  // _HID: Hardware ID
            Name (_CID, "INT3471")  // _CID: Compatible ID
            Name (_DDN, "IMX135-CRDG2")  // _DDN: DOS Device Name
            Name (_UID, "0")  // _UID: Unique ID
            Name (_DEP, Package (0x01)  // _DEP: Dependencies
            {
                PMIC
            })
            Name (_PLD, Package (0x01)  // _PLD: Physical Location of Device
            {
                ToPLD (
                    PLD_Revision           = 0x2,
                    PLD_IgnoreColor        = 0x1,
                    PLD_Red                = 0x0,
                    PLD_Green              = 0x0,
                    PLD_Blue               = 0x0,
                    PLD_Width              = 0x0,
                    PLD_Height             = 0x0,
                    PLD_UserVisible        = 0x1,
                    PLD_Dock               = 0x0,
                    PLD_Lid                = 0x0,
                    PLD_Panel              = "BACK",
                    PLD_VerticalPosition   = "CENTER",
                    PLD_HorizontalPosition = "RIGHT",
                    PLD_Shape              = "VERTICALRECTANGLE",
                    PLD_GroupOrientation   = 0x0,
                    PLD_GroupToken         = 0x0,
                    PLD_GroupPosition      = 0x0,
                    PLD_Bay                = 0x0,
                    PLD_Ejectable          = 0x1,
                    PLD_EjectRequired      = 0x1,
                    PLD_CabinetNumber      = 0x0,
                    PLD_CardCageNumber     = 0x0,
                    PLD_Reference          = 0x0,
                    PLD_Rotation           = 0x0,
                    PLD_Order              = 0x0,
                    PLD_VerticalOffset     = 0xFFFF,
                    PLD_HorizontalOffset   = 0xFFFF)

            })
            Method (_CRS, 0, NotSerialized)  // _CRS: Current Resource Settings
            {
                Name (SBUF, ResourceTemplate ()
                {
                    I2cSerialBusV2 (0x0010, ControllerInitiated, 0x00061A80,
                        AddressingMode7Bit, "\\_SB.PCI0.I2C2",
                        0x00, ResourceConsumer, , Exclusive,
                        )
                    I2cSerialBusV2 (0x000E, ControllerInitiated, 0x00061A80,
                        AddressingMode7Bit, "\\_SB.PCI0.I2C2",
                        0x00, ResourceConsumer, , Exclusive,
                        )
                    I2cSerialBusV2 (0x0050, ControllerInitiated, 0x00061A80,
                        AddressingMode7Bit, "\\_SB.PCI0.I2C2",
                        0x00, ResourceConsumer, , Exclusive,
                        )
                    I2cSerialBusV2 (0x0051, ControllerInitiated, 0x00061A80,
                        AddressingMode7Bit, "\\_SB.PCI0.I2C2",
                        0x00, ResourceConsumer, , Exclusive,
                        )
                    I2cSerialBusV2 (0x0052, ControllerInitiated, 0x00061A80,
                        AddressingMode7Bit, "\\_SB.PCI0.I2C2",
                        0x00, ResourceConsumer, , Exclusive,
                        )
                    I2cSerialBusV2 (0x0053, ControllerInitiated, 0x00061A80,
                        AddressingMode7Bit, "\\_SB.PCI0.I2C2",
                        0x00, ResourceConsumer, , Exclusive,
                        )
                })
                Return (SBUF) /* \_SB_.PCI0.I2C2.CAM0._CRS.SBUF */
            }

            Method (_STA, 0, NotSerialized)  // _STA: Status
            {
                If ((SCSS == One))
                {
                    Return (0x0F)
                }
                Else
                {
                    Return (Zero)
                }
            }

            Method (SSDB, 0, NotSerialized)
            {
                Name (PAR, Buffer (0x6C)
                {
                    /* 0000 */  0x00, 0x50, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // .P......
                    /* 0008 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0010 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0018 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x04, 0x00, 0x00,  // ........
                    /* 0020 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0028 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0030 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0038 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0040 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0048 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x08, 0x03,  // ........
                    /* 0050 */  0x09, 0x00, 0x02, 0x01, 0x00, 0x01, 0x00, 0x36,  // .......6
                    /* 0058 */  0x6E, 0x01, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // n.......
                    /* 0060 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0068 */  0x00, 0x00, 0x00, 0x00                           // ....
                })
                Return (PAR) /* \_SB_.PCI0.I2C2.CAM0.SSDB.PAR_ */
            }

            Method (_DSM, 4, NotSerialized)  // _DSM: Device-Specific Method
            {
                If ((Arg0 == ToUUID ("822ace8f-2814-4174-a56b-5f029fe079ee") /* Unknown UUID */))
                {
                    Return ("13P2BAD33")
                }

                If ((Arg0 == ToUUID ("26257549-9271-4ca4-bb43-c4899d5a4881") /* Unknown UUID */))
                {
                    If ((Arg2 == One))
                    {
                        Return (0x06)
                    }

                    If ((Arg2 == 0x02))
                    {
                        Return (0x02001000)
                    }

                    If ((Arg2 == 0x03))
                    {
                        Return (0x02000E01)
                    }

                    If ((Arg2 == 0x04))
                    {
                        Return (0x02005002)
                    }

                    If ((Arg2 == 0x05))
                    {
                        Return (0x02005103)
                    }

                    If ((Arg2 == 0x06))
                    {
                        Return (0x02005204)
                    }

                    If ((Arg2 == 0x07))
                    {
                        Return (0x02005305)
                    }
                }

                Return (Buffer (One)
                {
                     0x00                                             // .
                })
            }
        }
    }
```

</details>

Device Naming:   
- The IMX135 camera is explicitly named “CAM0”   

Hardware IDs:  
- _HID: “INT3471” (Likely refers to a specific controller chip or driver related to the IMX135)
- _CID: “INT3471” (Similar to _HID, could indicate compatibility information)
- _DDN: “IMX135-CRDG2” (This strongly suggests that this is indeed the IMX135 camera module.)  

Physical Location:  
- _PLD describes the camera’s physical placement within the device. It mentions a “BACK” panel, a vertical orientation, and right alignment.  

I2C Address/infos:  
- The dsdt file doesn’t directly list an I2C address for the IMX135. However, it does define several I2C bus instances (_CRS) with addresses.

## OV2740-CRDG2 is the Omnivision 2Mpx front camera
<details>
  <summary>CAM1: OV2740</summary>
        
```
    Scope (_SB.PCI0.I2C4)
    {
        Device (CAM1)
        {
            Name (_ADR, Zero)  // _ADR: Address
            Name (_HID, "INT3474")  // _HID: Hardware ID
            Name (_CID, "INT3474")  // _CID: Compatible ID
            Name (_DDN, "OV2740-CRDG2")  // _DDN: DOS Device Name
            Name (_UID, "0")  // _UID: Unique ID
            Name (_DEP, Package (0x01)  // _DEP: Dependencies
            {
                ^^I2C2.PMIC
            })
            Name (_PLD, Package (0x01)  // _PLD: Physical Location of Device
            {
                ToPLD (
                    PLD_Revision           = 0x2,
                    PLD_IgnoreColor        = 0x1,
                    PLD_Red                = 0x0,
                    PLD_Green              = 0x0,
                    PLD_Blue               = 0x0,
                    PLD_Width              = 0x0,
                    PLD_Height             = 0x0,
                    PLD_UserVisible        = 0x1,
                    PLD_Dock               = 0x0,
                    PLD_Lid                = 0x0,
                    PLD_Panel              = "FRONT",
                    PLD_VerticalPosition   = "CENTER",
                    PLD_HorizontalPosition = "RIGHT",
                    PLD_Shape              = "VERTICALRECTANGLE",
                    PLD_GroupOrientation   = 0x0,
                    PLD_GroupToken         = 0x0,
                    PLD_GroupPosition      = 0x0,
                    PLD_Bay                = 0x0,
                    PLD_Ejectable          = 0x1,
                    PLD_EjectRequired      = 0x1,
                    PLD_CabinetNumber      = 0x0,
                    PLD_CardCageNumber     = 0x0,
                    PLD_Reference          = 0x0,
                    PLD_Rotation           = 0x0,
                    PLD_Order              = 0x0,
                    PLD_VerticalOffset     = 0xFFFF,
                    PLD_HorizontalOffset   = 0xFFFF)

            })
            Method (_CRS, 0, NotSerialized)  // _CRS: Current Resource Settings
            {
                Name (SBUF, ResourceTemplate ()
                {
                    I2cSerialBusV2 (0x0036, ControllerInitiated, 0x00061A80,
                        AddressingMode7Bit, "\\_SB.PCI0.I2C4",
                        0x00, ResourceConsumer, , Exclusive,
                        )
                })
                Return (SBUF) /* \_SB_.PCI0.I2C4.CAM1._CRS.SBUF */
            }

            Method (_STA, 0, NotSerialized)  // _STA: Status
            {
                If ((SCSS == One))
                {
                    Return (0x0F)
                }
                Else
                {
                    Return (Zero)
                }
            }

            Method (SSDB, 0, NotSerialized)
            {
                Name (PAR, Buffer (0x6C)
                {
                    /* 0000 */  0x00, 0x50, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // .P......
                    /* 0008 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0010 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0018 */  0x00, 0x00, 0x00, 0x00, 0x01, 0x02, 0x00, 0x00,  // ........
                    /* 0020 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0028 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0030 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0038 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0040 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0048 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0050 */  0x09, 0x00, 0x02, 0x01, 0x00, 0x01, 0x00, 0xF8,  // ........
                    /* 0058 */  0x24, 0x01, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // $.......
                    /* 0060 */  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,  // ........
                    /* 0068 */  0x00, 0x00, 0x00, 0x00                           // ....
                })
                Return (PAR) /* \_SB_.PCI0.I2C4.CAM1.SSDB.PAR_ */
            }

            Method (_DSM, 4, NotSerialized)  // _DSM: Device-Specific Method
            {
                If ((Arg0 == ToUUID ("822ace8f-2814-4174-a56b-5f029fe079ee") /* Unknown UUID */))
                {
                    Return ("4SF259T2")
                }

                If ((Arg0 == ToUUID ("26257549-9271-4ca4-bb43-c4899d5a4881") /* Unknown UUID */))
                {
                    If ((Arg2 == One))
                    {
                        Return (One)
                    }

                    If ((Arg2 == 0x02))
                    {
                        Return (0x04003600)
                    }
                }

                Return (Buffer (One)
                {
                     0x00                                             // .
                })
            }
        }
    }
```

</details>

Device Naming:  
- The second camera is named “CAM1” within the dsdt.
  
Hardware IDs:  
- _HID: “INT3474” (Likely refers to a specific controller chip or driver related to the OV2740).
- _CID: “INT3474” (Similar to _HID, could indicate compatibility information)
- _DDN: “OV2740-CRDG2” (This strongly suggests that this is an OV2740 camera module.)
  
Physical Location:  
- _PLD describes the camera’s physical placement on a “FRONT” panel, centered and aligned to the right.
  
I2C Address/infos:
- We see that _CRS defines the I2C bus settings for CAM1.
- It uses AddressingMode7Bit, indicating a 7-bit addressing scheme common with many I2C devices.
- The ControllerInitiated setting means the camera itself initiates communication on the bus.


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

dmesg outputs :
```
> $ sudo dmesg | grep -i int347
[    5.901006] int3472-tps68470 i2c-INT3472:05: TPS68470 REVID: 0x21
[    5.901415] int3472-tps68470 i2c-INT3472:05: error -ENODEV: No board-data found for this model
```
(Only int3472 is found)
&
```
> $ sudo dmesg | grep -i ipu3
[    6.557199] ipu3_imgu: module is from the staging directory, the quality is unknown, you have been warned.
[    6.562099] ipu3-imgu 0000:00:05.0: enabling device (0000 -> 0002)
[    6.562395] ipu3-imgu 0000:00:05.0: device 0x1919 (rev: 0x1)
[    6.562442] ipu3-imgu 0000:00:05.0: physical base address 0x00000000f6000000, 4194304 bytes
[    6.692956] ipu3-cio2 0000:00:14.3: enabling device (0000 -> 0002)
[    6.693315] ipu3-cio2 0000:00:14.3: device 0x9d32 (rev: 0x1)
[    6.755653] ipu3-imgu 0000:00:05.0: loaded firmware version irci_irci_ecr-master_20161208_0213_20170112_1500, 17 binaries, 1212984 bytes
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

<details>
        <summary>(cf iactrllogic64.sys)</summary>

```
        > $ strings iactrllogic64.sys | grep -i "CrdG"
tps68470::SSCrdG2TiClock::SetHCLKAB
tps68470::SSCrdG2TiGpio::GpioOper
tps68470::SSCrdG2TiSensor::SSCrdG2TiSensor
tps68470::SSCrdG2TiSensor::SetSensorConf
tps68470::SSCrdG2TiSensor::SensorPowerOn
tps68470::SSCrdG2TiSensor::SensorPowerOff
tps68470::SSCrdG2TiSensor::MclkOutput
tps68470::SSCrdG2TiSensor::SetGpio
tps68470::SSCrdG2TiSensor::SetI2CDaisyChain
tps68470::CrdGTiGpio::GpioOper
tps68470::CrdG2TiGpio::GpioOper
tps68470::CrdG2TiQuantaGpio::GpioOper
tps68470::CrdGTiSensor::CrdGTiSensor
tps68470::CrdGTiSensor::SetSensorConf
tps68470::CrdGTiSensor::SensorPowerOn
tps68470::CrdGTiSensor::SensorPowerOff
tps68470::CrdGTiSensor::MclkOutput
tps68470::CrdGTiSensor::SetGpio
tps68470::CrdG2TiSensor::CrdG2TiSensor
tps68470::CrdG2TiSensor::SetSensorConf
tps68470::CrdG2TiSensor::SensorPowerOn
tps68470::CrdG2TiSensor::SensorPowerOff
tps68470::CrdG2TiSensor::MclkOutput
tps68470::CrdG2TiSensor::SetGpio
up6641::CrdGUpiGpio::GpioOper
up6641::CrdG2UpiGpio::GpioOper
up6641::CrdGUpiSensor::CrdGUpiSensor
up6641::CrdGUpiSensor::SetSensorConf
up6641::CrdGUpiSensor::SensorPowerOn
up6641::CrdGUpiSensor::SensorPowerOff
up6641::CrdGUpiSensor::MclkOutput
up6641::CrdGUpiSensor::SetGpio
up6641::CrdG2UpiSensor::CrdG2UpiSensor
up6641::CrdG2UpiSensor::SetSensorConf
up6641::CrdG2UpiSensor::SensorPowerOn
up6641::CrdG2UpiSensor::SensorPowerOff
up6641::CrdG2UpiSensor::MclkOutput
up6641::CrdG2UpiSensor::SetGpio
```
 
</details>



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

---

# Experimental Validation: Dell 7212 Board Data on Panasonic FZ-M1

## Summary

A proof-of-concept kernel patch was developed and tested by adding a new DMI entry for the Panasonic FZ-M1:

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

using the existing Dell Latitude 7212 TPS68470 platform description as a temporary substitute.

---

## Validation of the Initial Hypothesis

The original investigation concluded that camera initialization was failing because the Panasonic FZ-M1 was not present in:

```c
int3472_tps68470_board_data_table[]
```

causing the TPS68470 probe to abort immediately.

### Before the patch

```text
int3472-tps68470 i2c-INT3472:05: TPS68470 REVID: 0x21
int3472-tps68470 i2c-INT3472:05: error -ENODEV: No board-data found for this model
```

### After the patch

```text
int3472-tps68470 i2c-INT3472:05: TPS68470 REVID: 0x21
```

The following message completely disappeared:

```text
No board-data found for this model
```

This experimentally confirms that the Panasonic FZ-M1 was indeed blocked by the lack of TPS68470 board-data support.

---

## TPS68470 Platform Devices Now Created

After loading the patched module, Linux successfully creates all expected TPS68470 subdevices:

```text
tps68470-clk
tps68470-gpio
tps68470-regulator
```

Verified via sysfs:

```text
/sys/bus/platform/devices/tps68470-clk
/sys/bus/platform/devices/tps68470-gpio
/sys/bus/platform/devices/tps68470-regulator
```

and:

```text
/sys/devices/.../i2c-INT3472:05/tps68470-clk
/sys/devices/.../i2c-INT3472:05/tps68470-gpio
/sys/devices/.../i2c-INT3472:05/tps68470-regulator
```

This demonstrates that:

```text
Clock provider initialization succeeds
GPIO provider initialization succeeds
Regulator provider initialization succeeds
```

Therefore, TPS68470 setup now proceeds significantly further than on an unmodified kernel.

---

## Current Camera State

### Working

```text
ipu3-imgu
ipu3-cio2
Intel IPU3 firmware
TPS68470 initialization
TPS68470 clock provider
TPS68470 GPIO provider
TPS68470 regulator provider
```

### Still Missing

```text
IMX135 sensor registration
OV2740 sensor registration
Camera entities in media topology
Functional V4L2 camera pipeline
```

---

## Media Topology After Patch

The media graph still only exposes the IPU3 processing blocks:

```text
ipu3-imgu 0
ipu3-imgu 1
```

No camera sensors appear.

Missing entities:

```text
IMX135
OV2740
```

This confirms that TPS68470 initialization is no longer the blocking issue.

---

## ACPI State After Patch

The following ACPI devices are present:

```text
INT3470:00
INT3471:00
INT3471:01
INT3472:00
INT3472:01
INT3472:02
INT3472:03
INT3472:04
INT3472:05
INT3472:06
INT3472:07
INT3472:08
INT3474:00
INT3477:00
```

Camera-related ACPI objects remain visible:

```text
INT3471:00
INT3471:01
```

### INT3471:00

```text
Path: \_SB_.PCI0.I2C2.CAM0
UID : 0
ADR : 0x00000000
```

### INT3471:01

```text
Path: \_SB_.PCI0.LNK2
UID : 2
ADR : 0x00000000
```

However, neither device is currently bound to a Linux sensor driver.

---

## Important Discovery: INT3477 vs INT3479

The Dell 7212 board-data uses GPIO mappings attached to:

```text
i2c-INT3479:00
```

via:

```c
GPIO_LOOKUP("tps68470-gpio", 3, "reset", GPIO_ACTIVE_LOW)
GPIO_LOOKUP("tps68470-gpio", 4, "powerdown", GPIO_ACTIVE_LOW)
```

The Panasonic FZ-M1, however, exposes:

```text
INT3477:00
```

and no visible:

```text
i2c-INT3479:00
```

device appears in sysfs.

This suggests that while the Dell 7212 board-data is sufficient to initialize TPS68470 itself, it may not fully match the Panasonic camera topology.

---

## Updated Understanding

The investigation has now experimentally demonstrated the following progression:

```text
Before patch:

No TPS68470 board-data
        ↓
TPS68470 probe aborted
        ↓
No clock provider
No GPIO provider
No regulator provider
        ↓
No possibility of sensor initialization
```

```text
After patch:

TPS68470 board-data found
        ↓
TPS68470 probe succeeds
        ↓
tps68470-clk created
tps68470-gpio created
tps68470-regulator created
        ↓
Sensor initialization still fails
```

The bottleneck has therefore moved from:

```text
TPS68470 platform initialization
```

to:

```text
Camera sensor discovery
GPIO mapping
INT3471/INT3477 integration
IMX135 / OV2740 registration
```

---

## Updated Conclusion

The Panasonic FZ-M1 camera stack was definitively blocked by missing TPS68470 board-data support.

The experimental Dell 7212 board-data mapping successfully:

```text
Removes the -ENODEV failure
Allows TPS68470 initialization
Creates clock, GPIO and regulator platform devices
```

The remaining issue is no longer TPS68470-related.

Current evidence suggests that the next blocker lies in the connection between:

```text
INT3471
INT3477
IMX135
OV2740
```

and the GPIO/regulator mappings required for sensor registration.

A future Panasonic-specific board-data implementation will likely need to be derived from the Dell 7212 profile while adapting it to the actual INT3477-based camera topology exposed by the FZ-M1 firmware.
