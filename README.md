# Chromebook (Magolor / Jasper Lake) Speaker Fix for Linux Mint / Ubuntu-based distros

## The problem

On this device, after fully replacing ChromeOS with a mainline Linux distro
(no ChromeOS partition left), the internal speakers only produced sound
**while headphones were physically plugged into the 3.5mm jack**. As soon as
headphones were removed, PipeWire's sink would fall back to a "Dummy Output"
and no sound would play at all — even though the underlying ALSA hardware
(`speaker-test -D hw:0,0`) worked perfectly fine in every state.

Headphone jack detection itself worked correctly at the kernel level
(`amixer -c 0 cget numid=6` correctly reported `on`/`off` on plug/unplug).
The problem was entirely in **PipeWire/WirePlumber's port-availability
logic combined with the ALSA UCM (Use Case Manager) profile shipped for
this card**, which only defines a `"Headphones"` output port — there is no
separate `"Speaker"` port defined in the UCM profile at all. Because that
one port is tagged `type: Headphones` with an `availability group`,
PipeWire marks it "not available" whenever the jack is unplugged and
refuses to open the device, regardless of the physical speaker hardware
being perfectly usable.

## Confirmed hardware

| Component | Detail |
|---|---|
| Chromebook codename | **Magolor** (board), **Magma** (product) |
| Platform | Intel Jasper Lake |
| CPU | Intel Celeron N4500 @ 1.10GHz |
| Audio PCI ID | `8086:4dc8` (Intel Jasper Lake HD Audio controller) |
| Codec | Realtek **RT5682** (headphone/mic codec) |
| Speaker amp | Realtek **RT1015P** (smart amp) |
| ALSA card name | `sof-rt5682` |
| ALSA long card name | `Google-Magma-rev13-Magolor` |
| Firmware | coreboot, **MrChromebox UEFI Full ROM** (`MrChromebox-2603.1`) |
| Kernel driver | SOF (`snd_sof_pci_intel_icl`), **not** AVS |
| OS tested on | Linux Mint 22.3 "Zena" (Ubuntu 24.04 / Noble base) |
| Kernel tested on | `7.0.0-28-generic` |

This almost certainly affects **any Dedede-family Chromebook using
Jasper Lake + RT5682 + RT1015P/RT1015**, run under any Ubuntu/Debian-based
distro with PipeWire + WirePlumber (Mint, Pop!_OS, elementary OS, vanilla
Ubuntu, etc.). It may also be relevant to other Jasper Lake boards using
the same codec combination, even if the board codename differs.

## Prerequisites

1. Full UEFI firmware via [MrChromebox](https://mrchromebox.tech/) (not
   stock ChromeOS/depthcharge firmware).
2. Audio card already recognized by ALSA as `sof-rt5682` — if `aplay -l`
   only shows HDMI devices, first run the
   [chromebook-linux-audio](https://github.com/WeirdTreeThing/chromebook-linux-audio)
   script to get SOF + the codec bound correctly. This repo's fix is a
   **follow-up step** for people who already have the card detected but
   speakers are jack-gated.

## The fix

Instead of trying to patch the UCM profile (non-trivial, and risks
breaking the existing "Headphones" behavior), we add a **second,
independent PipeWire sink** that talks directly to the raw ALSA hardware
device (`hw:0,0`), completely bypassing ACP/UCM's port-availability logic.
Since raw ALSA playback works correctly in every jack state, this sink
always works.

### 1. Create the PipeWire config

```bash
mkdir -p ~/.config/pipewire/pipewire.conf.d
nano ~/.config/pipewire/pipewire.conf.d/10-direct-speaker.conf
```

Paste (see [`configs/10-direct-speaker.conf`](configs/10-direct-speaker.conf)
in this repo):

```
context.objects = [
    {   factory = adapter
        args = {
            factory.name     = api.alsa.pcm.sink
            node.name         = "direct-speaker"
            node.description  = "Jasper Lake Speaker (Direct)"
            media.class       = "Audio/Sink"
            api.alsa.path     = "hw:0,0"
            audio.format      = "S16LE"
            audio.rate        = 48000
            audio.channels    = 2
            audio.position    = "FL,FR"
        }
    }
]
```

### 2. Restart the audio stack

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

### 3. Confirm

```bash
wpctl status
```

You should see a new sink called **"Jasper Lake Speaker (Direct)"**. It
becomes the default sink automatically. Test with:

```bash
paplay /usr/share/sounds/alsa/Front_Center.wav
```

Sound should now play through the internal speakers whether or not
anything is plugged into the headphone jack. This survives reboot because
`~/.config/pipewire/pipewire.conf.d/` is loaded on every PipeWire startup.

## Known limitations

- This does **not** fix automatic headphone-jack switching. Headphone
  jack detection works correctly at the kernel/ALSA level (`Headphone
  Jack` mixer control), but with this fix in place, audio simply always
  routes to the direct-speaker sink. Plugging in headphones will not
  automatically mute the speakers or reroute audio to the jack, because
  that logic still lives in the UCM profile this fix bypasses.
- If you need working headphone output, you'll need to separately select
  the "Jasper Lake HD Audio Stereo" (ACP) sink instead of "Jasper Lake
  Speaker (Direct)" while headphones are plugged in, then switch back
  afterward.
- Volume keys / media keys may not be bound to any action by default in
  some desktop environments (e.g. XFCE) even though the keypresses are
  correctly detected (verify with `xev`). This is unrelated to the SOF/ACP
  issue above and just needs manual keyboard shortcut binding in your DE's
  settings (e.g. `xfce4-settings-manager` → Keyboard → Application
  Shortcuts, bound to `pactl set-sink-volume @DEFAULT_SINK@ +5%` /
  `-5%` / `pactl set-sink-mute @DEFAULT_SINK@ toggle`).

## Diagnostic reference

See [`system-info.txt`](system-info.txt) for the full raw output of
`aplay -l`, `lspci`, `dmesg` snippets, UCM profile contents, and other
diagnostics collected while working through this issue, in case it helps
someone confirm they're hitting the same root cause.

## Credits / related projects

- [WeirdTreeThing/chromebook-linux-audio](https://github.com/WeirdTreeThing/chromebook-linux-audio) —
  gets SOF audio + UCM working in the first place on Chromebooks; this
  fix is meant to complement it, not replace it.
- [MrChromebox](https://mrchromebox.tech/) — full UEFI firmware for
  Chromebooks, required before any of this works.

## Contributing

If you have a Dedede/Jasper Lake Chromebook and this fix works (or
doesn't) for your specific board, please open an issue with your board
codename (`cat /sys/class/dmi/id/board_name`) and codec combo
(`cat /proc/asound/cards`) so we can build out a compatibility table.
