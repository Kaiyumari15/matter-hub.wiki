# Flashing the Dongle 

The Dongle I have comes with firmware meant for use with Zigbee Smart Home protocol, not Matter.

I originally tried to use a helper website by the GitHub user (darkxst), but was having issues with drivers and the browsers I tried having an issue with this approach. Instead I researched a manual way and sourced the firmware from [this GitHub repository](https://github.com/darkxst/silabs-firmware-builder/tree/main/firmware_builds/zbdonglee) by the same user. Here are the steps I took all together. 

### First Attempt

1. **Download the driver.** I downloaded the driver from [here](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)
2. **Install the driver.** I used task manager to update the driver for the dongle, manually selecting the path I downloaded the driver to.
3. **Run the silabls-firmware-builder tool.** With the drivers sorted I can use the tool.
    - I had to remove the case around the dongle's PCB to hold the boot button while I plugged it in to enter "boot mode".
    - Here I hit a lot of problems. All together I did some research and found a way to do it manually

### Trying the manual way

1. **Download the file.** Here I did use AI to help me understand the file naming structure, enabling me to select the correct file out of the >50 in the folder. What I learned is;
    - The start is the protocol. `rcp` for Radio Co-Processor (just does as told by another chip), `ncp` for Network Co-Processor (chip does most of the 'thinking'), or `ot-rcp` for Open-Thread Radio Co- Processor (for only Thread/Matter purposes. I'm going to look for an `rcp` firmware so that I can use this dongle for other projects later on without having to flash it again.
    - Most of the files have a version number next. I can just look for the highest one which fits the other criteria
    - Finally, after 'zbdonglee' (name of the dongle) there is the baud rate. This is effectively the 'maximum speed' of firmware uploads and this value is set in the bootstrap loader of the dongle. 
    - Using this information I've chosen the file named [`rcp-uart-802154-v4.3.2-zbdonglee-115200.gbl`](https://github.com/darkxst/silabs-firmware-builder/blob/main/firmware_builds/zbdonglee/rcp-uart-802154-v4.3.2-zbdonglee-115200.gbl).
    - I named the file `firmware.gbl`

2. **Download [`universal-silabs-flasher`](https://github.com/NabuCasa/universal-silabs-flasher).**
4. **Run the `flash` command**. 
    - Found the COM port via Device Manager. I also researched what exactly a COM port is, and I will be making some notes to myself about it.
    - Used the GitHub `readme` to construct my command.

Here is my finished PowerShell line; `universal-silabs-flasher --device COM5 flash --firmware firmware.gbl`.

When I ran this it complained of cross-flashing. Which I learned is when you change a firmware on a device to one that has a significantly different purpose or structure, and basically the tool is warning me to check I'm not making a mistake. I added the `--allow-cross-flashing` flag and ran the command again. Also worth noting I didn't add the `--boot-loader-reset` argument as it says in the readme because I have already reset it using the physical button on the PCB, and I didn't have to define the baud rate as it defaults to 115200 which is correct for my dongle.

I actually faced some more problems here. The command kept failing saying it was not in boot mode. Using a loop in my terminal to run the `probe` command I found that my dongle seemed to only be in boot mode while I kept holding the boot button on the PCB. This was probably what was causing problems the first time around.

## Verifying my success

I verified the dongle was flashed successfully by running the `probe` command after the flash. This is because otherwise I would be fighting two unknowns when trying to prove the Dongle works with the RaspberyPi

<img width="1695" height="369" alt="image" src="https://github.com/user-attachments/assets/2a62c414-498d-4e5f-b1fe-a8e22033418c" />
