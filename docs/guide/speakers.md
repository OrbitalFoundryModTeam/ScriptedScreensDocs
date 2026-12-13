# Wired speakers and voice

You can ring a shift bell in the workshop and the greenhouse from one console. This setup uses a Lua chip, two vanilla speakers, ScriptedScreens 1.1.3 and StationeersLua 1.1.2 or newer. You only need the AI add-on if you want voice commands or spoken replies.

## Ring a bell in two rooms

Put a Passive Speaker or Klaxon Speaker in each room. Wire both to the console's data network. Assign the workshop speaker to **d0** and the greenhouse speaker to **d1**. Check that they have power, the volume is up and there's air in both rooms.

Run `Examples/BaseSpeakers.lua` or paste this into the chip.

```lua
local rooms = {"d0", "d1"}
local id, err = ss.play_sound(ss.sounds.CompletedChime, {
    speakers = rooms, volume = 0.5, id = "shift"
})
if not id then print(err) end
while true do ic.yield() end
```

You should hear the chime in both rooms. Leave out `speakers` and it plays at the console.

The list takes 1–32 entries. Use pin names (`"d0"` to `"d5"`) or numeric device IDs from `device_list()`. If you list a speaker twice, it still plays once. ScriptedScreens checks the pins when you send the list, so send it again if you reassign one.

## Play music or video

In `Examples/MediaPlayer.lua`, change `local speakers = nil` to `local speakers = {"d0", "d1"}`. That one setting covers both songs and videos. Paste a direct link to the file into the player. Everyone needs to be able to open that link.

| What you play | What players hear |
| --- | --- |
| [MP3, OGG or WAV](../api/sound) | Your game downloads the track once and starts both speakers together. Someone joining later may hear a different part of the song. |
| [Video](../api/media) | The picture stays on the console. As you walk between rooms, the soundtrack switches to the nearest audible speaker. The server must have experimental video enabled. |
| [Spoken text](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai-voice) | Each player hears the AI reply from the nearest selected speaker, so you can hear it in the workshop while a friend listens in the greenhouse. |

If you're writing your own player, put `speakers` in the props of the `sound` or `media` element. To send the soundtrack to the greenhouse alone, call `player:set_props({speakers = {"d1"}})` on the video element. The video keeps playing.

## Talk to the console

With [StationeersLua AI](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai) installed, you can talk straight to the console. It has its own mic and speaker. Try `Examples/chat_basic.lua` from the AI mod, or run `Examples/ss_slai_chat.lua` if you'd like to type your questions.

To talk from either room, print two copies of **Kit (Lua Audio)** and build a **Lua Microphone** in each room. Keep the original speakers on d0 and d1, or build Lua Speakers with extra kits. Assign the mics to d2 and d3.

The chip starts listening in both rooms and announces dinner right away. It doesn't wait for someone to speak.

```lua
local speech, tts = slai.speech(), slai.tts()
local request = speech.listen({microphones = {"d2", "d3"}, require_ptt = true})
local reply = tts.speak("Dinner is ready.", {speakers = {"d0", "d1"}})
```

Each listen handles one request. If two people might speak at once, try the [multiplayer intercom](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai-voice#when-two-people-talk-at-once). Check the pins before switching scripts. The intercom pairs each mic with its speaker on d0/d1 and d2/d3.

## If a room is silent

- If `ss.play_sound` returns `nil, "no_speaker"`, check the list and the data cable. Use names for pins and numbers for device IDs. If the chip can't find any of those speakers, the console stays silent too.
- If the chime works but a song or video won't play, check media permissions and your mute setting. Make sure the link opens the file itself.
- Move closer to the speaker and check its power and volume. A speaker in vacuum stays silent.
