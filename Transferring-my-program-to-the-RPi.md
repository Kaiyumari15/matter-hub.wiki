## Downloading `chip-tool` onto the RPi 

I need `chip-tool` as this is how I run the Matter commands, but to build it on the RPi would take a few hours, and there are no (easily sourced at least) docker containers for `chip-tool` so instead I will be using `snap` to download a pre-built build of `chip-tool`.

1. **Install `chip-tool` using `snap`**.
2. **Connect it with hardware** using `sudo snap connect chip-tool:_`. Without this step `chip-tool` would not be able to use the hardware, which is half of it's purpose.
3. Update code to use `chip-tool` directly as a command

## Moving my program onto the RPi

- [I made some changes](https://github.com/Kaiyumari15/matter-hub/commit/5c5736bbfe8e7e11d1e70a33dc21b8249988c081) to update the code to work on Linux instead of in WSL. This was just updating some syntax on command usage and adjusting comments accordingly.
- As my project is already a git repository stored on GitHub, I used `git clone` on the RPi to get my project source code. 
- I installed `cargo` on my RPi so that I could build my project. I customised the installation to be minimal to save space, as I will only be using cargo to build my project here. Everything else I can do from my laptop and push to my repository as needed.
- I installed and used the `sqlite3` tool to create and manage the database file on the RPi. This involved running the SQL I previously had saved in the [`./migrations` folder](https://github.com/Kaiyumari15/matter-hub/tree/main/migrations)
- I had to do [another commit](https://github.com/Kaiyumari15/matter-hub/commit/e86b98e99ae4064d2dbfcdc1af44d3974d0eb657) to fix the database connection to use the `.env` file value
