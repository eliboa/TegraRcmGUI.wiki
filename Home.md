# Troubleshooting

## Driver install issues
For those having problems installing APX driver :
Install and launch [Zadig](https://zadig.akeo.ie/). Plug your Switch in RCM mode, then select Options > List All Devices.
Select the APX device and check wich driver is installed for this specific device. If libusbK is not the current driver, install it.
![](https://preview.ibb.co/hTZDbJ/zadig.png)

## Manually download Linux kernel from SoulCipher repo
Download [this file](https://github.com/SoulCipher/shofel2_linux/archive/master.zip) from [SoulCipher repo](https://github.com/SoulCipher)

Extract zip file and move the content from "shofel2_linux-master" directory to : 
- "C:\Users\YOU\AppData\Roaming\TegraRcmGUI\shofel2" if you used the MSI Installer to install TegraRcmGUI
- "APP_DIR\shofel2" if you're using TegraRcmGUI binaries.

# Tutorials

## How to install Hekate "CFW" + Homebrew Launcher (FW 4.x -> 5.x)
[![YOUTUBE](https://img.youtube.com/vi/25SnHathrHk/0.jpg)](https://www.youtube.com/watch?v=25SnHathrHk)
