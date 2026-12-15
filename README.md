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
- The Piper voice `en_US-hfc_male-medium` (both the `.onnx` and `.onnx.json` files) in `~/.local/share/piper/voices/`
- `ffmpeg`, `jq`, `libpulse` (`paplay`), `libnotify` (`notify-send`), `util-linux` (`flock`)

All tool paths are fixed in the script. Edit the variables at the top to change them.

## Install

To have an AI coding agent (Claude Code, Codex, opencode and similar) set it up for you, see [Set up with an AI agent](#set-up-with-an-ai-agent).

1. Clone the repo:

   ```sh
   git clone https://github.com/dreed47/radio-health.git ~/code/radio-health
   ```

2. Install Piper if you don't have it:

   ```sh
   uv tool install piper-tts
   ```

3. Download the voice:

   ```sh
   mkdir -p ~/.local/share/piper/voices
   cd ~/.local/share/piper/voices
   base=https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/hfc_male/medium
   curl -fLO "$base/en_US-hfc_male-medium.onnx"
   curl -fLO "$base/en_US-hfc_male-medium.onnx.json"
   ```

4. Link the script onto your `PATH`:

   ```sh
   ln -s ~/code/radio-health/radio-health ~/.local/bin/radio-health
   ```

5. Check that F2 is free (no output means free):

   ```sh
   hyprctl binds -j | jq -r '.[] | select(.key=="F2" and .modmask==0) | .description'
   ```

6. Add the key binding to `~/.config/hypr/bindings.lua`. If F2 is taken, pick another key:

   ```lua
   -- Radio health: press F2 to hear the OmaDoctor health summary in a radio voice.
   o.bind("F2", "Radio health readout", os.getenv("HOME") .. "/.local/bin/radio-health")
   ```

7. Reload Hyprland, then press F2:

   ```sh
   hyprctl reload
   ```

## Set up with an AI agent

Paste this prompt into your coding agent:

```text
Set up radio-health on this Omarchy machine by following the agent
instructions at https://github.com/dreed47/radio-health/blob/main/AGENTS.md.
Ask me before changing any key binding, and stop to ask if a step fails.
```

The agent instructions are in [AGENTS.md](AGENTS.md).

## Change the voice or wording

- **Voice:** download another [Piper voice](https://huggingface.co/rhasspy/piper-voices) and change `VOICE` at the top of the script.
- **Number of items read:** change `MAX_ITEMS`.
- **How old a saved scan can be:** change `MAX_AGE` (seconds).
- **Opening line and pronunciation:** edit the `TEXT=` line. Text inside `[[ ]]` is read as exact phonemes.

## Safety

- Text from the scan is treated as untrusted. The script keeps only letters, digits and simple punctuation, so scan text can't inject Piper phonemes.
- Only one readout runs at a time. Pressing F2 again while it's speaking does nothing.
- The scan is read-only.
