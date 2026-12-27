# Run hello.jhp from the editor

Use a Linux Wayland session with Vulkan 1.1, glibc 2.34+ and libxkbcommon.

## Install with jpm

On x86-64 or AArch64 Linux, install Jihoop for native programs, Jihoop Script
for extensions and language tools, and Jem for editing.

```sh
jpm install jihoop --tag v0.19.0
jpm install jihoop-script --tag v0.5.0
jpm install jem --tag v0.3.0
jem
```

The [release](https://github.com/jihoop-lang/jem/releases/tag/v0.3.0)
includes the default extensions and Nanum Gothic fonts. To edit without a
Script runtime, run `jem --safe-mode`.

Try a [quick fix](editing.md#try-a-quick-fix) with `jem --lsp first.jhp`.
The editor explains an error and lets you review the suggested change.

## Run the example

From the Jem checkout, use jbuild 0.2.1 with the versions above. If you built
Jihoop Script locally, set `JIHOOP_SCRIPT` to the absolute path of
`jihoop-script/out/bin/jihoop-script`.

```sh
jihoop fetch
jbuild build
out/jem examples/init.jhps examples/hello.jhp
```

Review the example configuration before running it. In `init.jhps` press Ctrl+A and Ctrl+Enter. When the J turns mint, press Ctrl+Tab and then Alt+R. Look for program output below the source. Alt+T hides the panel.

![Output in the terminal below hello.jhp](@/terminal.png)

[Example settings](@/init.jhps) · [Example source](@/hello.jhp) · [Troubleshooting](troubleshooting.md)
