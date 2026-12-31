---
title: PipeWire
---
## Set the Sample Rate

1. Create the folder for your settings:
   ```bash
   mkdir -p ~/.config/pipewire/pipewire.conf.d
   ```
2. Put these lines in `~/.config/pipewire/pipewire.conf.d/10-clock-rate.conf`:
   ```
   context.properties = {
       default.clock.rate = 96000
       default.clock.allowed-rates = [ 44100 48000 88200 96000 176400 192000 ]
   }
   ```
3. Restart PipeWire:
   ```bash
   systemctl --user restart pipewire
   ```
