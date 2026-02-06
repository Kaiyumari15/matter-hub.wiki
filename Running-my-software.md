Before I could build and run my project I had to install `cargo`. I did this following the documentation available on the official Rust Handbook. I then also installed `sqlite3` and used it to create my database file following the schema in `/migrations` folder.

Next I built my project using `cargo run`. Although it built correctly first time, I had a series of errors I had to solve before I was able to correctly commission and then send commands to the bulb. Including;
 - Updating `command::new` calls to work on Linux, as opposed to their original WSL based implementation.
 - Incorrect SQL for creating the table; I had to remove a column I previously planned to use for storing the "device type". This was replaced by my implementation of "device capabilities", where I store the clusters and commands a device accepts.
 - Debugging and fixing errors during commissioning; Type errors caused by JSON conversion and expected types.
 - And more...

After these fixes I used my project to commission my Tapo smart bulb to the Matter thread, and successfully sent a command to toggle the light on/off.