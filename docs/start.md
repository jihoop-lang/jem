# Run hello.jhp from the editor

From the Jem checkout on Linux, prepare Jihoop, Jihoop Script and jbuild. Use a Wayland session with Vulkan 1.1, glibc 2.34+ and libxkbcommon.

## Install with jpm

On x86-64 or AArch64 Linux with Wayland, install Jihoop Script for extensions
and Jem for the editor and built-in terminal.

```sh
jpm install jihoop-script --tag v0.3.0
jpm install jem --tag v0.2.0
jem
```

The [release](https://github.com/jihoop-lang/jem/releases/tag/v0.2.0)
includes the default extensions and Nanum Gothic fonts. To edit without a
Script runtime, run `jem --safe-mode`.

## Run the example

```sh
jihoop fetch
jbuild build
out/jem examples/init.jhps examples/hello.jhp
```

Review the example configuration before running it. In `init.jhps` press Ctrl+A and Ctrl+Enter. When the J turns mint, press Ctrl+Tab and then Alt+R. Look for program output below the source. Alt+T hides the panel.

![Output in the terminal below hello.jhp](@/terminal.png)

[Example settings](@/init.jhps) · [Example source](@/hello.jhp) · [Troubleshooting](troubleshooting.md)
