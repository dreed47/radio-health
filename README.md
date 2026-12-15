# radio-health

Speaks a short system-health summary in an "over the radio" voice, like air traffic control or a dispatch radio. Press F2 to hear it.

It reads results from the [OmaDoctor](https://github.com/Davedes83/OmaDoctor) Omarchy plugin, turns them into a spoken line with [Piper](https://github.com/OHF-Voice/piper1-gpl), and adds a radio effect with `ffmpeg`: a narrow, muffled sound band, compression, grit, light static, and a short beep.

## What it says

- When nothing needs attention: "Control, this is Omarchy. All systems nominal."
- When something needs attention: the overall status, then up to five items, problems first. If there are more, it says "More in the doctor panel."
- When OmaDoctor isn't installed: "Doctor plugin not installed."
- When the scan fails: "Health scan failed. Check the doctor panel."

If the voice can't play (for example, Piper or the voice file is missing), you get a desktop notification instead.

"Omarchy" is spoken as "oh-MATCH-ee" (silent R). The script passes exact phonemes to Piper (`[[ oʊmˈætʃi ]]`) so the pronunciation doesn't drift.

## Speed

OmaDoctor saves every scan to `~/.local/state/omadoctor/last-scan.json`. If that scan is less than 5 minutes old, the readout uses it and starts in about one second. Otherwise, the script runs a fresh OmaDoctor quick scan, which takes about five seconds.

## Requirements

- Omarchy with the OmaDoctor plugin at `~/.config/omarchy/plugins/davedes.omadoctor`
- Piper at `~/.local/bin/piper` (for example, `uv tool install piper-tts`)
- The voice model `en_US-hfc_male-medium.onnx` at `~/.local/share/rex-static/models/`
- `ffmpeg`, `jq`, `libpulse` (`paplay`), `libnotify` (`notify-send`), `util-linux` (`flock`)

All tool paths are fixed in the script. Edit the variables at the top to change them.

## Install

1. Link the script onto your `PATH`:

   ```sh
   ln -s ~/code/radio-health/radio-health ~/.local/bin/radio-health
   ```

2. Add the key binding to `~/.config/hypr/bindings.lua`:

   ```lua
   -- Radio health: press F2 to hear the OmaDoctor health summary in a radio voice.
   o.bind("F2", "Radio health readout", "/home/david/.local/bin/radio-health")
   ```

3. Reload Hyprland:

   ```sh
   hyprctl reload
   ```

## Safety

- Text from the scan is treated as untrusted. The script keeps only letters, digits and simple punctuation, so scan text can't inject Piper phonemes.
- Only one readout runs at a time. Pressing F2 again while it's speaking does nothing.
- The scan is read-only.
