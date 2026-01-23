## Installing PiOS

When I was initially looking for potential projects to do with a Raspberry Pi I came across a magazine on Libby ([Raspberry Pi Official Magazine](https://magazine.raspberrypi.com/)) which included a guide on how to set up PiOS.

Here's what I did

1. **Download Raspberry Pi Imager.** I sourced this from the [Official Raspberry Pi software page](https://www.raspberrypi.com/software/)
2. **Run Raspberry Pi Imager with a microSD card inserted.** Run the wizard and select the model. Raspberry Pi 4 series for me.
3. **Select OS.** I chose PiOS Lite as I won't be using the GUI or any apps included in the Full version and it would just be wasted storage and memory.
4. **Customise the Pi.** This included setting up hostname, a user account, Wifi, Remote Access (SSH) and Raspberry Pi Connect. The wizard made this all very straight forward.
    - Here I setup SSH with public key authentication and generated a key using `ssh-keygen`. This is so that I can easily interact with the Pi's terminal from VSC on my laptop.
    - I did not enable Raspberry Pi Connect. This is because I have setup SSH and I do not need Connect as well.
5. **Write to the microSD card.** 

<img width="1015" height="680" alt="image" src="https://github.com/user-attachments/assets/82276626-0bbc-403b-9191-8fe85badb851" />
