# Wired speakers and voice

ScriptedScreens 1.1.3 lets you select wired speakers from Lua. It requires StationeersLua 1.1.2 or newer. You only need the AI add-on if you want voice commands or spoken replies.

## Choose where sound plays

Leave out `speakers` to play at the console. To add a wired output, connect a Passive Speaker or Klaxon Speaker to the console's data network. Name it **Main Speaker** with the Labeller and check its power, volume, and air pressure.

```lua
local id, err = ss.play_sound(ss.sounds.CompletedChime, {
    speakers = {"console", "Main Speaker"}, volume = 0.5
})
if not id then print(err) end
while true do ic.yield() end
```

The chime plays at both outputs. Remove `"console"` to play only at the named speaker.

| Entry | Output |
| --- | --- |
| `"console"` | The screen itself |
| `"Main Speaker"` | First connected speaker with that exact Labeller name, including capitalization |
| `"d1"` | The speaker assigned to pin d1 in the console configuration. Pins run from d0 to d5. |
| A number | The device reference ID from `ic.find()` or `device_list()` |

Use up to 32 entries. Duplicate outputs play once. Resend the list after you change a name or pin assignment.

### Look up speakers by name

The bundled `Examples/BaseSpeakers.lua` uses `ic.find("Main Speaker")` to get a reference ID. This also lets you address a device named `console` or `d0` through `d5`, which are reserved in speaker lists. For multiple speakers with the same label, pass the list returned by `ic.find_all`.

```lua
local ids = ic.find_all("Main Speaker")
if #ids > 0 then
    ss.play_sound(ss.sounds.CompletedChime, {speakers = ids})
end
```

## Play music or video

In `Examples/MediaPlayer.lua`, change `local speakers = nil` to `local speakers = {"console", "Main Speaker"}`. That one setting covers both songs and videos. Paste a direct link to the file into the player. Everyone needs to be able to open that link.

| What you play | What players hear |
| --- | --- |
| [MP3, OGG or WAV](../api/sound) | Your game downloads the track once and starts all selected outputs together. Someone joining later may hear a different part of the song. |
| [Video](../api/media) | List one speaker to use it exclusively. With multiple speakers, each player hears the nearest audible one on the list. The server must have experimental video enabled. |
| [Spoken text](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai-voice) | Each player hears the AI reply from the nearest selected speaker. |

If you're writing your own player, put `speakers` in the props of the `sound` or `media` element. To return to the console alone, call `player:set_props({speakers = {"console"}})` on the video element. The video keeps playing.

## Talk to the console

With [StationeersLua AI](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai) installed, you can talk straight to the console. It has its own mic and speaker. Try `Examples/chat_basic.lua` from the AI mod, or run `Examples/ss_slai_chat.lua` if you'd like to type your questions.

To use two microphones, print two copies of **Kit (Lua Audio)** and build two **Lua Microphones**. Assign two speakers to d0 and d1 and the mics to d2 and d3. The AI add-on uses pin names or device IDs in its lists.

These calls are independent. The first listens on either microphone. The second tests speaker output immediately.

```lua
local speech, tts = slai.speech(), slai.tts()
local request = speech.listen({microphones = {"d2", "d3"}, require_ptt = true})
local reply = tts.speak("Speaker test.", {speakers = {"d0", "d1"}})
```

Each listen handles one request. If two people might speak at once, try the [multiplayer intercom](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai-voice#when-two-people-talk-at-once). Check the pins before switching scripts. The intercom pairs each mic with its speaker on d0/d1 and d2/d3.

## Troubleshooting

- If `ss.play_sound` returns `nil, "no_speaker"`, check the list and the data cable. Check the spelling and capitalization of Labeller names or use numeric device IDs. If the chip can't find any of those speakers, the console stays silent too.
- If the chime works but a song or video won't play, check media permissions and your mute setting. Make sure the link opens the file itself.
- Move closer to the speaker and check its power and volume. A speaker in vacuum stays silent.
