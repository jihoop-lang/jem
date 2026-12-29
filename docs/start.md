# Run hello.jhp from the editor

Use a Linux Wayland session on x86-64 or AArch64 with Vulkan 1.1,
glibc 2.34+ and libxkbcommon.

## Install with Jihoop

Put Git and [Jihoop 0.26.0 or later](https://jihoop-lang.github.io/jihoop/#install)
on `PATH` to install or build Jem 0.8.0.
To install directly from Git, run `jihoop install jem` or
`jihoop install https://github.com/jihoop-lang/jem.git`.
To install your checkout, run these commands inside it.

```sh
jihoop install .
export PATH="$HOME/.local/bin:$PATH"
jem
```

The installation includes IBM Plex Mono, IBM Plex Sans, Nanum Gothic and the default extensions.
Jem uses Jihoop for extensions and its language server. Run `jem --safe-mode`
to keep both off. Set `JIHOOP` to select a specific compiler executable.

Try a [quick fix](editing.md#try-a-quick-fix) with `jem --lsp first.jhp`.
The editor explains an error and lets you review the suggested change.

## Run the example

From the Jem checkout, read [the example settings](@/init.jhp) before
loading them. Checking the file runs its Jihoop code with your permissions.

```sh
jihoop fetch
jihoop build --offline
out/jem --check-config examples/init.jhp
out/jem examples/init.jhp examples/hello.jhp
```

In `init.jhp` press **Ctrl+A** and **Ctrl+Enter**. When the dot at the bottom left turns green,
press **Ctrl+Tab** and then **Alt+R**. Look for program output below the
source. **Alt+T** hides the panel.

![Output in the terminal below hello.jhp](@/terminal.png)

[Write commands](extensions.md) · [Example source](@/hello.jhp) · [Troubleshooting](troubleshooting.md)
