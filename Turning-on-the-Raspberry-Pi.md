At this point I have connected the dongle to the Raspberry Pi (RPi) via USB, inserted my microSD card to the RPi and plugged the power cable in.

## Connecting via SSH
First I set up the connection in VSC by adding the following to my .ssh/config file

```
Host callumsraspberrypi
    HostName callumsraspberrypi.local
    User callumt
    IdentityFile ~/.ssh/id_ed25519

```

The `IdentityFile` is the path to the key I generated when I was [setting up the RPI](https://github.com/Kaiyumari15/matter-hub/wiki/Setting-up-the-Raspberry-Pi), and the other setting were also configured at that stage.

## Setting Up Docker
I need Docker so that I can easily and quickly install OpenThread Border Router (OTBR). OTBR was built by Google/Nest and handles a lot of the extremely low-level stuff for me. For example translating communications between the Sonoff Dongle and the RPi via USB as well as giving me a small dashboard for interacting with the Thread.

1. **Install Docker using `get-docker.sh` script**. The script handles all of this for me.
2. **Download and run the container**. At this point I also had to reflash the dongle as I couldn't get the container to run correctly. The command I used for this was very confusing for me especially as I have not worked with Docker before, so I got Gemini to help and then explain it to me and I have made some notes for myself. I also had to deal with port conflict errors and a tool called `socat` to open `localhost:8080` to other devices on my network.
3. **Form the Thread using the new web dashboard**. I used the default settings for now.
4. **Find and save relevant keys**. TLV, PAN ID and PSKc are now all saved somewhere private.