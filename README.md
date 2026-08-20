# omarchy-g14-tools

Hardware tuners for the ASUS ROG Zephyrus G14 (GA403UI) on Omarchy/Arch.

Each script exists because something on this machine does not behave the way
the documentation says it does. Read the header comment before changing one.

| script | what it works around |
| --- | --- |
| `omarchy-gpu` | supergfxctl GPU modes. The internal panel is wired to the AMD iGPU, so Integrated mode keeps the display alive; it only removes the dGPU from the render path. Mode changes apply on **reboot**. |
| `omarchy-hdr` | Explicit HDR toggle. Automatic HDR is deliberately off: every app declaring HDR content dragged the whole panel in and out of PQ mode. Uses `hyprctl eval`, not `keyword` — keyword refuses to run against Hyprland's Lua parser. |
| `omarchy-bass` | Speaker DSP tuning. |
| `super-battery` | Clamps CPU package power limits. Writes the `asus-armoury` sysfs attributes **directly**: `asusctl armoury set` reports success and changes nothing here ("Multiple asusd interfaces devices found"), and has been observed to SIGABRT. |

## Notes that cost real debugging time

* **`hyprctl dispatch` takes Lua on Hyprland 0.56+.** It wraps the argument as
  `return hl.dispatch(<arg>)`, so legacy strings like
  `movetoworkspace 3,address:0x…` are silent no-ops.
* **Toggling HDR can leave the panel flashing** until a full reboot. No
  compositor-level reload clears it — the display controller's firmware state
  survives them.
* **`asusctl slash --disable`** turns off the lid light bar and persists to
  `/etc/asusd/slash.ron`. Unlike `armoury`, this path actually works.

## Install

    cp bin/* ~/.local/bin/

## License

MIT
