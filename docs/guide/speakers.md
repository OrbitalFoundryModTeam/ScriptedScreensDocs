# Wired speakers

ScriptedScreens 1.1.3 lets you select wired speakers from Lua. It requires StationeersLua 1.1.2 or newer.

## Choose where sound plays

Omit both options to play at the console. To use a Passive Speaker or Klaxon Speaker, connect it to the console’s data network and check its power, volume and air pressure.

Use the same pin numbers as `ic.read()`. For example, assign a speaker to **d1** in the console configuration. This plays a chime at the console and on pin 1.

```lua
local id, err = ss.play_sound(ss.sounds.CompletedChime, {
    speakers = {"console", 1}, volume = 0.5
})
if not id then print(err) end
while true do ic.yield() end
```

Use `speakers = {1}` for the wired speaker alone. The host determines which pin numbers are valid.

### Look up speakers by name

Use the Labeller to name a speaker **Main Speaker**. You can then use its reference ID without assigning a pin, as in `Examples/BaseSpeakers.lua`.

```lua
local speaker = ic.find("Main Speaker")
if speaker then
    ss.play_sound(ss.sounds.CompletedChime, {speaker_ids = {speaker}})
end
```

Use `ic.find_all()` for multiple matches. You can combine the two lists in one call.

```lua
ss.play_sound(ss.sounds.CompletedChime, {
    speakers = {"console", 0, 1},
    speaker_ids = ic.find_all("Main Speaker")
})
```

The two lists accept up to 32 entries in total. Each output plays once, even if both lists select it. Send the lists again after changing pin assignments or looking up a new name.

## Play music or video

In `Examples/MediaPlayer.lua`, set `local speakers = {"console", 1}` or `local speaker_ids = ic.find_all("Main Speaker")`. Both settings apply to songs and videos. Paste a direct link to the file into the player. Everyone needs to be able to open that link.

| What you play | What players hear |
| --- | --- |
| [MP3, OGG or WAV](../api/sound) | Your game downloads the track once and starts all selected outputs together. Someone joining later may hear a different part of the song. |
| [Video](../api/media) | List one speaker to use it exclusively. With multiple speakers, each player hears the nearest audible one on the list. The server must have experimental video enabled. |

If you're writing your own player, put `speakers`, `speaker_ids` or both in the props of the `sound` or `media` element. To return to the console alone, call `player:set_props({speakers = {"console"}})` on the video element. Passing either list replaces the entire selection. The video keeps playing.

## Troubleshooting

- If `ss.play_sound` returns `nil, "no_speaker"`, check the list and the data cable. Check pin assignments and the IDs returned by `ic.find()`. If the chip can't find any of those speakers, the console stays silent too.
- If the chime works but a song or video won't play, check media permissions and your mute setting. Make sure the link opens the file itself.
- Move closer to the speaker and check its power and volume. A speaker in vacuum stays silent.
