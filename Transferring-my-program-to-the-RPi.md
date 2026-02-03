## Downloading `chip-tool` onto the RPi 

I need `chip-tool` as this is how I run the Matter commands, but to build it on the RPi would take a few hours, and there are no (easily sourced at least) docker containers for `chip-tool` so instead I will be using `snap` to download a pre-built build of `chip-tool`.

1. **Install `chip-tool` using `snap`**.
2. **Connect it with hardware** using `sudo snap connect chip-tool:_`. Without this step `chip-tool` would not be able to use the hardware, which is half of it's purpose.
3. Update code to use `chip-tool` directly as a command

## Moving my program onto the RPi

TODO
