# The issue

**`rs-matter` is not currently in a usable state for my project**. It is mainly being developed for use in devices, not controllers. I have looked for Rust alternatives and only found `matc`, a more community driven Rust implementation of Matter, aimed for use with controllers. However this is also much too early in development. I wouldn't even be able to get what I currently have working with `chip-tool` working with this system.

# The plan

**Decision**: To continue using `chip-tool` and move onto another project shortly.

**Reason**: Some of the logic issues I am having can be solved by using 'interactive mode' on `chip-tool`. Without swapping my entire project into C++, which I am not currently familiar with, this is the only feasible option I have.

**Execution**: Introduce my code from my `chip-tool` attempt into this repository and move forward from there, swapping to 'interactive mode' rather than spawning new processes for each command execution.

Should `rs-matter` or `matc` reach a point in development where it's use becomes an option for this project I will swap to use it but this may not happen for months.