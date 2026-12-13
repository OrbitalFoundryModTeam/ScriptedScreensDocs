# Wired speakers and voice

**ScriptedScreens 1.1.3** can send a chime or a music track to several rooms. You need StationeersLua 1.1.2 or newer and a console with a Lua chip. Vanilla speakers work without any AI add-on.

## Ring a bell in two rooms

Connect two Passive Speakers or Klaxon Speakers to the console's data network. Assign them to **d0** and **d1**. Check their power, volume and the atmosphere in each room. Run `Examples/BaseSpeakers.lua` or try this on the chip.

```lua
local rooms = {"d0", "d1"}
local id, err = ss.play_sound(ss.sounds.CompletedChime, {
    speakers = rooms, volume = 0.5, id = "shift"
})
if not id then print(err) end
while true do ic.yield() end
```

The chime comes from both speakers. Leave out `speakers` to hear it at the console instead. A list can contain 1–32 pin names (`"d0"` to `"d5"`) or numeric device reference IDs from `device_list()`. Duplicate IDs play once. Pins are resolved when you send the list. Send it again after reassigning a pin.

## Play music or video

Open `Examples/MediaPlayer.lua` and change `local speakers = nil` to `local speakers = {"d0", "d1"}`. Enter a direct file URL reachable by each player.

| What you play | What players hear |
| --- | --- |
| [MP3, OGG or WAV](../api/sound) | Each client downloads one clip and starts the selected speakers together. Players who join later can start at a different point. |
| [Video](../api/media) | The picture stays on the screen. Each client routes the soundtrack to its nearest audible speaker. Video is experimental and needs server approval. |
| [Spoken text](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai-voice) | With the optional AI add-on, each nearby player hears the reply at the closest selected speaker. |

For a custom player, supply `speakers` in the props of a `sound` or `media` element. To move a video soundtrack while the picture keeps playing, call `player:set_props({speakers = {"d1"}})` on the element handle.

## Talk to the console

Install [StationeersLua AI](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai) for voice input and generated speech. The console has a built-in microphone and speaker. Try the AI mod's `Examples/chat_basic.lua` for voice or `Examples/ss_slai_chat.lua` for a text field.

To extend the console to another room, print **Kit (Lua Audio)** and choose **Lua Microphone**. You can use a Lua Speaker from the same kit or keep your vanilla speakers. For example, with speakers on d0 and d1 and microphones on d2 and d3, these calls start a listen and a separate announcement.

```lua
local speech, tts = slai.speech(), slai.tts()
local request = speech.listen({microphones = {"d2", "d3"}, require_ptt = true})
local reply = tts.speak("Dinner is ready.", {speakers = {"d0", "d1"}})
```

Each listen takes one utterance. For simultaneous players, see the [multiplayer intercom](https://orbitalfoundrymodteam.github.io/StationeersLuaDocs/guide/slai-voice#when-two-people-talk-at-once). Its example pairs a microphone and speaker on d0/d1, then another pair on d2/d3.

## If a room is silent

- `nil, "no_speaker"` from `ss.play_sound` means the list is invalid or no selected speaker is on the chip's network. Check that you used pin **names** or device **IDs**. A failed selection doesn't fall back to the screen.
- Try the built-in chime before testing a URL. If the chime works, check media permissions and the client's mute setting. A video link must point to playable media, not a web page.
- A speaker in vacuum stays silent. Check the speaker's volume and power, then try standing closer.
