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

- GND: 1, 5, 8, 11, 15, 18, 21, 24   
- DCIN: 2, 3, 4 (16V supply from the docking port to the tablet, tolerance being 15.2V-17.6V)  
- 5VCC from tablet: 6, 7 (used for USB supply)  
- DOCKING#: 9 (pulled high when disconnected, not used by the KB so it should be what makes the tablet identify connection to a dock and not a KB, measured 33kΩ, but found sources saying 47kΩ)  
- DOCKING/ACCESSORY: 10(# pulled high when disconnected), 12 (loop, connection detection to dock or KB)  
- +3.3V (role unknown, potentially reserved dev pins): 13, 14  
- USB2.0 D-: 16  
- USB2.0 D+: 17  
- USB3.0 TX+: 19  
- USB3.0 TX-: 20  
- USB3.0 RX+: 22  
- USB3.0 RX-: 23   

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

Alternatively, this [python script](https://github.com/morganlowe/fzm1-linux-pen-enabler) by morganlowe takes another path to get the same result, use the approach you prefer.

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

#### Current status of analysis
==> refer to [Camera_Investigation dedicated readme](/Camera_Investigation.md)


## Bunsenlabs
Specific config can be seen [here](https://github.com/matmutant/Bunsenlabs-UserConfig)

