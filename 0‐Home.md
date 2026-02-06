## Contents

In chronological order

1. [Home](https://github.com/Kaiyumari15/matter-hub/wiki)
2. [rs-matter Update](https://github.com/Kaiyumari15/matter-hub/wiki/%60rs%E2%80%90matter%60-Update)
3. [Setting up the Raspberry Pi](https://github.com/Kaiyumari15/matter-hub/wiki/Setting-up-the-Raspberry-Pi)
4. [Setting up the Sonoff Dongle](https://github.com/Kaiyumari15/matter-hub/wiki/Setting-up-the-Sonoff-Dongle)
5. [Turning on the Raspberry Pi](https://github.com/Kaiyumari15/matter-hub/wiki/Turning-on-the-Raspberry-Pi)
6. [Transferring my build to the Raspberry Pi](https://github.com/Kaiyumari15/matter-hub/wiki/Transferring-my-program-to-the-RPi)
7. [Running my software](https://github.com/Kaiyumari15/matter-hub/wiki/Running-my-software)


## Project Introduction

I am interested in **developing a Matter smart home hub** for personal use and educational gain.

Having just finished making a semi-functional Matter hub in Rust using `chip-tool`, I am now wanting to move from the use of `chip-tool` to `rs-matter`. The main reason being that `chip-tool` is not intended to be used the way I have, and this is causing me issues logically in my development of the hub and adding time delays/resource cost caused by starting a new process for each `chip-tool` command. Also the fact that I initially took the project up out of interest and for education and I believe I have learned what I can from `chip-tool` regarding Matter.

## The End Goal

To **create a headless Matter hub in Rust using `rs-matter`** capable of 
- Commissioning devices
- Issues commands to devices
- Reading stored device state (e.g. to generate front-end)
- Handle 'events' on the Matter thread (e.g. when a device's state is changed by a controller other than this hub)
- Handling the set-up and execution of automations/tasks (e.g. when a Matter temp sensor reads a value above 20C a given bulb should move to red colour)
- Facilitating the above via a HTTP web-server, using `rs-matter` to handle the Matter implementation

## Constraints

1. AI should be used only in a 'guiding' manner, not to generate any code directly or debug every issue I have, I should be doing my own debugging and research
2. I will not have to upgrade any of my existing hardware.
3. All code should be easily readable and well documented (doc-commented as well as decisions, debugging or logic explanations present in Git Pages where relevant)

## Starting place

I currently have:
- Hardware sorted;
    - Raspberry Pi
    - Matter Radio Dongle
- My own Matter hub source code using `chip-tool`, capable of;
    - Commissioning devices by creating a process to run `chip-tool` commands
    - Storing commissioned devices in a SQLite database
    - Issuing commands by creating a process to run `chip-tool` commands
    - Facilitating the via a HTTP web-server (Axum)
