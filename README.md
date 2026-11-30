# Hue Tap Dial to Sonos in Home Assistant

This is how I control a Sonos Era 100 in my bathroom with a Philips Hue Tap Dial switch, using Home Assistant.

It is shared as is, for reference. It uses my entity names and my dial's address, so expect to adapt it rather than drop it in.

## What the controls do

| Control | Action |
|---|---|
| Dial | Volume up or down. Turning faster takes bigger steps: 3%, 6% or 10% |
| Button 1 | Play / pause |
| Button 2 short press | Plays a Spotify playlist, shuffled |
| Button 2 long press | Plays the "1000 80s Hits" radio station |
| Button 3 | Previous track |
| Button 4 | Next track |

## What you need

* **ZHA** (the built in Zigbee integration). The triggers listen for `zha_event` from the dial. If your dial is on the Hue Bridge or Zigbee2MQTT, the triggers will need rewriting for that integration.
* The **Sonos** integration. Volume, play/pause and track skipping go to the Sonos player entity.
* **Music Assistant** with the **Spotify** provider (and Radio Browser for the radio station). Button 2 uses `music_assistant.play_media` on the Music Assistant player entity.

No helpers are needed.

## What is here

| File | Contents |
|---|---|
| [hue_tap_dial_2_bathroom_era_100_media_controls.yaml](hue_tap_dial_2_bathroom_era_100_media_controls.yaml) | The automation, in the same format as `automations.yaml` |

To use it, create a new automation in Home Assistant, switch to YAML mode, and paste in everything except the first `- id:` line (or paste the whole thing into `automations.yaml`).

## Things to change for your setup

* **Dial address.** Replace `00:17:88:01:0d:7c:12:fd` (six places) with your dial's IEEE address. In ZHA, open the dial's device page; the IEEE is listed under Zigbee info.
* **Sonos player.** Replace `media_player.era_100_bathroom` with your Sonos entity.
* **Music Assistant player.** Replace `media_player.era_100_bathroom_ma` with the Music Assistant entity for the same speaker.
* **Playlist.** Replace `spotify://playlist/6KQhQhMXMnihs5q07Qj6o3` with your own playlist, and change the radio station name if you want a different one.

## Notes

* The dial sends some stray steps with `transition_time` 8. The automation ignores those so the volume does not jump.
* The triggers use the IEEE address instead of a device ID, so they keep working if the dial is re-paired.
* This started from the gtunes-dev Tap Dial Media blueprint and was converted to a plain automation.
