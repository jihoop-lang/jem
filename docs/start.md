# Run hello.jhp from the editor

From the Jem checkout on Linux, prepare Jihoop, Jihoop Script and jbuild. Use a Wayland session with Vulkan 1.1, glibc 2.34+ and libxkbcommon.

## Run the example

```sh
jihoop fetch
jbuild build
out/jem examples/init.jhps examples/hello.jhp
```

Review the example configuration before running it. In `init.jhps` press Ctrl+A and Ctrl+Enter. When the J turns mint, press Ctrl+Tab and then Alt+R. Look for program output below the source. Alt+T hides the panel.

![Output in the terminal below hello.jhp](@/terminal.png)

[Example settings](@/init.jhps) · [Example source](@/hello.jhp) · [Troubleshooting](troubleshooting.md)
