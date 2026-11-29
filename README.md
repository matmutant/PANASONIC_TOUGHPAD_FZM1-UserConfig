# PANASONIC_TOUGHPAD_FZM1-UserConfig
The following is my own Windows11/FydeOS/Debian13.7/Bunsenlabs Carbon/... UserConfig on a PANASONIC TOUGHPAD FZ-M1
> [!CAUTION]
> The following shall be followed carefully as it is nothing but an end-user notepad listing things that worked (or didn't) at some point of time

## Why going rugged?
You already know why.

## Hardware
### Disassembly guides
#### Video by protoncomputers
[![Watch the video](https://img.youtube.com/vi/g2-gWtlfr4U/hqdefault.jpg)](https://youtu.be/g2-gWtlfr4U)

#### Full disassembly guide (pdf) by MrJoshua
[Read it here](https://tigerstyle.co.uk/docs/MrJoshuaFZM1.pdf) | [Mirror as of 2024-08-21](MrJoshuaFZM1.pdf)

### Docking Port pinout
#### KB Docking port analysis
![KB_docking_port](/Ressources/KB_Docking_Port.jpg)

![Picture of inside of the tablet docking port](Ressources/Docking_Port_Inside_.jpg)

#### KB "USB" port analysis
![KB_USB_port](/Ressources/KB_USB_port.jpg)
I got the following pinout for the little 4 pins port near the pogo pins of the iKey IK-PAN-FZM1-C1 keyboard:

- The first pin is connected to pogos pin connectors 6 & 7, previously identified as VCC/5V by u/michielsanders
- The second pin is connected to pogo pin 17, previously identified as D+
- The third pin is connected to pogo pin 16, previously identified as D-
- The fourth pin is connected to pogo pins 1 & 24, previously identified and confirmed as GND (0Ω to GND pin of KB external USB port)

#### FZ-VEBM12 Docking port analysis

- GND: 1, 5, 8, 15, 18, 21, 24 
- ? but shorted together: 2, 3, 4
- (5VCC from tablet): 6, 7
- +5.2V: 9
- 100Ω bridge: 10, 12
- ?: 11
- +3.3V: 13, 14
- (D- from tablet): 16
- (D+ from tablet): 17
- ?: 19
- ?: 20
- ?: 22
- ?: 23 

## Panasonic Recovery Disc Creation Utility
[Recovery Disc Creation Utility (Recovery Image Downloading Edition) for Windows 10 Recovery Image Download Service (v5.00L10) - Windows 10 preinstalled model ](https://global-pc-support.connect.panasonic.com/dldocs/079074)

## Gnome-based DE
### How to use the FZ-M1 without any external KeyBoard
#### Access the keyboard from inside the Gnome based DE
Under accessibility setings, look for "Keyboard and text input" menu. There select "Virtual Keyboard"

#### Access the keyboard from the logon screen
Under accessibility settings, select "Display accessibility options from Quick Settings"

## Additional Panasonic Hardware support
### Touch mode and passive stylus
See the excellent work done by MichaelH1981: [FZ-M1-Touch-Mode](https://github.com/MichaelH1981/fz-m1-touch-mode/blob/main/README.en.md). In a few words, it allows for a full support of the capacities/modes of the screen digitizer, including: 
- touch
- pen
- pen-touch
- glove
- water

Making it possible to use stock Panasonic passive stylus which was not possible until September 2026.

### Programmable buttons
In order to make programmable buttons work, two opposite approaches have been used : 
- Specific [kernel module](https://github.com/matmutant/tbtn-driver) adapted for the FZ-M1 based on [tbtn driver](https://github.com/matmutant/tbtn-driver) for FZ-G1.
- Dedicated [service](https://github.com/MichaelH1981/fz-m1-buttons) which allows for it to work without worrying about direct kernel compatibility. 

### Ultra low backlight support
Although Gnome Shell only allows for 75 as minimal screen brightness, the hardware actually supports much lower values, as low as 15 still very readable or 5 (barely readable but still without any visible flicker). As the slider seems not to be configurable, install and use ```brightnessctl```   
```
brightnessctl set 15
```
Sadly this won't make the slider go lower, it only allows to override it on a per need basis.  

On systems using ```xfce4-power-manager```, simply override the lower limit by adding a configuration  property :  
```
xfconf-query -c xfce4-power-manager -p /xfce4-power-manager/brightness-slider-min-level -t int -s 15 --create
```


### Rear camera support [WIP]
> [!NOTE]
> Rear camera is still a black hole in the config. I couldn't make it work and apparently no one else did either.
> Front camera works, but as a USB device, whereas it seems to also have IPU3 config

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



checking ACPI tables : 
```sudo cat /sys/firmware/acpi/tables/DSDT > dsdt.bin``` then ```iasl -d dsdt.bin```  
contains the following regarding cameras : 

#### IMX135-CRDG2 is the 13Mpx CMOS Sony IMX135 rear camera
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

#### OV2740-CRDG2 is the Omnivision 2Mpx front camera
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

#### Current status of analysis
Current evidence strongly suggests that the failure occurs before IMX135 probing.

Windows drivers contain multiple TPS68470 platform-specific implementations:

- CrdGTiSensor
- CrdG2TiSensor
- SSCrdG2TiSensor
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


providing:

- GPIO handling
- MCLK generation
- I²C daisy-chain configuration
- voltage rail control
- sensor power sequencing

The Panasonic ACPI tables expose:

- INT3471 (IMX135 sensor)
- INT3472 (TPS68470 PMIC)
- module identifier "13P2BAD33"
- six camera-related I²C devices

Linux successfully detects the TPS68470 PMIC but aborts initialization with:

    No board-data found for this model

The absence of IMX135 and OV2740 entities in the media graph indicates that sensor power-up and board-specific initialization never complete.


## Bunsenlabs
Specific config can be seen [here](https://github.com/matmutant/Bunsenlabs-UserConfig)

