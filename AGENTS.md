# Agent instructions: set up radio-health

These steps are for an AI coding agent installing radio-health for a user on an Omarchy (Hyprland) machine. The script speaks the OmaDoctor health summary in a radio voice when the user presses a key.

## Rules

- Ask the user before you change any key binding or edit `~/.config/hypr/bindings.lua`.
- Back up `~/.config/hypr/bindings.lua` before you edit it (for example, copy it to `bindings.lua.bak.<epoch>`).
- Don't overwrite an existing file at `~/.local/bin/radio-health` or an existing voice file without asking.
- The script is read-only toward the system. Don't change it to need `sudo`.
- If a step fails, stop and tell the user the exact error. Don't work around it silently.

## Steps

1. Check that this is Omarchy with Hyprland: `hyprctl version` must succeed.

2. Check that OmaDoctor is installed: `~/.config/omarchy/plugins/davedes.omadoctor/backend/doctor.sh` must exist. If it doesn't, tell the user that radio-health needs the [OmaDoctor](https://github.com/Davedes83/OmaDoctor) plugin and stop.

3. Check the system tools. Each must exist at this exact path:
   - `/usr/bin/ffmpeg` (package `ffmpeg`)
   - `/usr/bin/jq` (package `jq`)
   - `/usr/bin/paplay` (package `libpulse`)
   - `/usr/bin/notify-send` (package `libnotify`)
   - `/usr/bin/flock` (package `util-linux`)

   If any is missing, tell the user which package to install with `sudo pacman -S <package>`. Don't run `sudo` yourself.

4. Check for Piper at `~/.local/bin/piper`. If it's missing and `uv` is available, run `uv tool install piper-tts`. If `uv` is missing, ask the user how they want to install Piper.

5. Download the voice if it isn't already in `~/.local/share/piper/voices/`:

   ```sh
   mkdir -p ~/.local/share/piper/voices
   cd ~/.local/share/piper/voices
   base=https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/hfc_male/medium
   curl -fLO "$base/en_US-hfc_male-medium.onnx"
   curl -fLO "$base/en_US-hfc_male-medium.onnx.json"
   ```

   Both files are required.

6. Clone the repo, if it isn't already cloned, and link the script:

   ```sh
   git clone https://github.com/dreed47/radio-health.git ~/code/radio-health
   ln -s ~/code/radio-health/radio-health ~/.local/bin/radio-health
   ```

7. Test it before you bind a key: run `~/.local/bin/radio-health` and confirm it exits with status 0. Ask the user whether they heard the voice.

8. Find a free key. F2 is the default. Check it:

   ```sh
   hyprctl binds -j | jq -r '.[] | select(.key=="F2" and .modmask==0) | .description'
   ```

   No output means F2 is free. If it's taken, tell the user what uses it and suggest another free key.

9. With the user's approval, back up `~/.config/hypr/bindings.lua`, then add this at the end (with the key they chose):

   ```lua
   -- Radio health: press F2 to hear the OmaDoctor health summary in a radio voice.
   o.bind("F2", "Radio health readout", os.getenv("HOME") .. "/.local/bin/radio-health")
   ```

10. Run `hyprctl reload`, then `hyprctl configerrors`. If there are errors, restore the backup and tell the user.

11. Ask the user to press the key. Setup is done when they confirm they hear the readout.

## How it behaves

- It plays a short static burst at once, so the user knows the key worked.
- It uses OmaDoctor's saved scan (`~/.local/state/omadoctor/last-scan.json`) if it's under 5 minutes old. Otherwise it runs a fresh quick scan, which takes about 5 seconds.
- It says "Control, this is Omarchy. All systems nominal." when nothing needs attention. Otherwise it reads the overall status and up to 5 items, problems first.
- If the voice can't play, it shows a desktop notification instead.

## Troubleshooting

- **Only static, then silence, and a notification:** Piper or the voice file is missing. Repeat steps 4 and 5.
- **"Doctor plugin not installed":** OmaDoctor isn't at `~/.config/omarchy/plugins/davedes.omadoctor`.
- **"Health scan failed":** run `sh ~/.config/omarchy/plugins/davedes.omadoctor/backend/doctor.sh quick | jq .` and check the output.
- **Nothing at all when pressing the key:** check the binding with `hyprctl binds -j | jq '.[] | select(.description=="Radio health readout")'`.
