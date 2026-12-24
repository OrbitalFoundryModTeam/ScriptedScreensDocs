# Media Streaming (Video)

By default, the soundtrack comes from the screen. In 1.1.3 or newer, set `speaker_ids = {ic.find("Main Speaker")}` to select a [wired speaker](../guide/speakers) by its Labeller name. Add `speakers = {"console"}` to keep the screen as an option. Each player hears the nearest audible output across both lists. Passing either list to `set_props` replaces the whole selection. If none are audible, the video continues silently while the screen is in range.

```lua
local player = ui:element({
    id = "player", type = "media",
    rect = { unit = "px", x = 0, y = 0, w = 480, h = 272 },
    props = {
        url = "https://example.com/video.mp4",
        -- speakers = {0, 1},  -- optional
        playing = "true",
        volume = "0.8",
        loop = "true",
    },
})
```

Look at the screen and use **Ctrl+Alt+MouseWheel** to adjust its volume. You can mute all media in the client config. Sound fades as pressure drops and goes silent in vacuum.

If the game changes the audio mix while an airlock pressurizes, it can interrupt playback. The player restarts the clip if the server still has it marked as playing.

| Prop | Description |
|---|---|
| `speakers` | Numeric pin indices and/or `"console"`. Use `player:set_props({speakers = {"console"}})` to return to the screen. |
| `speaker_ids` | Device reference IDs. Use `speaker_ids = ic.find_all("Main Speaker")` for all matching devices. |
| `url` | HTTP/HTTPS URL to a video file |
| `playing` | `"true"` / `"false"` |
| `volume` | `"0"` to `"1"` (default 1) |
| `loop` | `"true"` / `"false"` |
| `time` | Seek to specific time in seconds |

## Server Config

| Setting | Default | Description |
|---|---|---|
| `EnableExperimentalVideo` | `false` | Must be enabled on server |
| `AllowMediaPlayback` | `true` | Master switch for all media |
| `AllowedMediaTypes` | `mp4` | Separate file extensions with commas. Set this to `mp4,webm` to play both formats. |
| `MaxVideoWidth` / `MaxVideoHeight` | 640 / 360 | Maximum video texture dimensions |
| `MaxVideoFps` | 60 | Frame rate limit |

Every player needs a direct link they can open. If an MP4 won’t play, try a WebM file with VP8 video and Vorbis audio. Make sure the server allows `webm` first.

## Client Config

| Setting | Default | Description |
|---|---|---|
| `EnableMediaLocally` | `true` | Turn this off to skip media on your computer. |
| `ClientMasterVolume` | `0.5` | Scale all media audio |
| `VideoViewDistance` | `30` | Sets the range in meters for video and its soundtrack. Set to `0` to use the normal screen range and `AudioMaxDistance` for sound. |
