# ThinkPad E14 Gen 8: no sound on Linux — fix (Senary SN6140)

Fixes speakers and headphones producing no sound on the Lenovo ThinkPad E14
Gen 8 under Linux, including Ubuntu, Linux Mint, Fedora and Arch Linux.

## Problem

The Senary Audio (formerly Conexant) SN6140 codec in this model requires
vendor-specific initialisation that the Linux kernel does not currently
perform for it. As a result:

- the sound card is detected and the output device is listed
- playback appears to work (level meters move), but no sound is produced
- headphones are detected, but are also silent
- the internal microphone is not affected

The issue occurs with BIOS 1.02 (`R3AET28W`). As of November 2026,
`fwupdmgr get-updates` offers no newer BIOS for this model.

## Affected hardware

| Model | Codec | Vendor ID | Subsystem ID | BIOS |
|---|---|---|---|---|
| ThinkPad E14 Gen 8 (Intel) | SN6140 | `0x14f11f87` | `0x17aa513e` | 1.02 (`R3AET28W`) |

To check your system:

```bash
cat /proc/asound/card*/codec#* | grep -E "Codec|Vendor Id|Subsystem Id"
cat /sys/class/dmi/id/bios_version
```

Other Lenovo models using the SN6140 may be affected. See
[Other models](#other-models).

## Requirements

- Linux kernel 7.0 or newer (older kernels may not detect the sound card on
  this platform; works on 7.0 and 7.2)
- The `snd_hda_intel` driver with `CONFIG_SND_HDA_PATCH_LOADER` enabled
  (default on Ubuntu, Linux Mint, Fedora and Arch kernels)

Works on Linux Mint 22.3 (HWE), Linux Mint 27 and Fedora 45 with BIOS 1.02
(`R3AET28W`).

## Quick test

Applies the fix until the next reboot, without changing any files. Requires
`alsa-tools`.

```bash
sudo apt install alsa-tools    # Debian, Ubuntu, Linux Mint
sudo dnf install alsa-tools    # Fedora
sudo pacman -S alsa-tools      # Arch
```

Start audio playback, then run:

```bash
sudo hda-verb /dev/snd/hwC0D0 0x1b 0x300 0x042e
sudo hda-verb /dev/snd/hwC0D0 0x1b 0x300 0x130a
sudo hda-verb /dev/snd/hwC0D0 0x1b 0x300 0x12a0
```

Sound should start after the last command. If `/dev/snd/hwC0D0` does not
exist, list the available devices with `ls /dev/snd/` and use the matching
`hwC*D*` device.

## Installation

The fix uses the kernel's HDA patch loader, which applies the register writes
whenever the codec is initialised, including after suspend.

1. Create the HDA patch file:

   ```bash
   sudo nano /lib/firmware/sn6140-audio-fix
   ```

   With the following content:

   ```
   [codec]
   0x14f11f87 0x17aa513e 0

   [verb]
   0x1b 0x300 0x042e
   0x1b 0x300 0x130a
   0x1b 0x300 0x12a0
   ```

2. Create the module option file, which tells the driver to load the patch:

   ```bash
   sudo nano /etc/modprobe.d/sn6140-audio-fix.conf
   ```

   With the following content:

   ```
   options snd-hda-intel patch=sn6140-audio-fix
   ```

   Both files are also provided in this repository and can be copied directly.

3. Rebuild the initramfs:

   ```bash
   sudo update-initramfs -u    # Debian, Ubuntu, Linux Mint
   sudo dracut -f              # Fedora
   sudo mkinitcpio -P          # Arch
   ```

4. Reboot.

To confirm the patch is loaded:

```bash
cat /sys/module/snd_hda_intel/parameters/patch
```

The output should be `sn6140-audio-fix`.

## Uninstallation

```bash
sudo rm /etc/modprobe.d/sn6140-audio-fix.conf /lib/firmware/sn6140-audio-fix
```

Rebuild the initramfs as in step 3 and reboot.

## Limitations

The fix enables output only. It does not include the speaker equaliser and
dynamic range tuning applied on Windows, so the speakers may sound different.

## Troubleshooting

**The quick test works, but the installed fix does not.**
Confirm the active driver is `snd_hda_intel`:

```bash
lspci -k | grep -A3 -i audio
```

The `patch=` option is not used by other drivers such as SOF. Also make sure the
file name in the `.conf` file matches the patch file name exactly.

**`/dev/snd/` contains only `seq` and `timer`.**
The kernel does not detect the sound card. Use a newer kernel (see
[Requirements](#requirements)).

## Other models

This fix is only confirmed for the ThinkPad E14 Gen 8. If another
SN6140-based model shows the same symptoms, the quick test can be used to check
whether the same register writes help. If they do, replace `0x17aa513e` on the
`[codec]` line with that model's Subsystem ID.

Do not apply this fix to systems with a different codec.

## Technical details

The SN6140 exposes vendor-specific registers through node `0x1b`, written
with verb `0x3`. The 16-bit payload encodes `register << 8 | value`.

| Payload | Register | Value |
|---|---|---|
| `0x042e` | `0x04` | `0x2e` |
| `0x130a` | `0x13` | `0x0a` |
| `0x12a0` | `0x12` | `0xa0` |

These writes come from the codec initialisation sequence of the official
Windows driver (`CHDRT64ISST.sys`). The kernel currently applies only a generic
Lenovo fixup to this model, which does not include them.

## Upstream status

Not yet supported in the mainline kernel.

## License

[MIT No Attribution](LICENSE). Provided as-is, without warranty. Not
affiliated with Lenovo or Senary Audio.
