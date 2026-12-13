# Media Streaming (Video)

Play HTTP video streams on your UI. By default the soundtrack plays at the screen. In 1.1.3 you can send it to [wired speakers](../guide/speakers). Each player hears the nearest audible output from the list. If none are available, the picture continues silently.

```lua
local player = ui:element({
    id = "player", type = "media",
    rect = { unit = "px", x = 0, y = 0, w = 480, h = 272 },
    props = {
        url = "https://example.com/video.mp4",
        -- speakers = {"d0", "d1"},  -- optional
        playing = "true",
        volume = "0.8",
        loop = "true",
    },
})
```

- Audio responds to atmosphere — muffled in vacuum, normal in pressurized rooms
- Players adjust per-screen volume with **Ctrl+Alt+MouseWheel**
- Global mute toggle in client config
- If the game applies a **mixer snapshot** (for example during an airlock pressurisation cycle), playback that was interrupted is **restarted** when the server still expects the clip to be playing — audio no longer stays permanently silent after that transition

| Prop | Description |
|---|---|
| `speakers` | 1–32 pins or numeric device IDs. Change with `player:set_props({speakers = {"d1"}})`. |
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
| `AllowedMediaTypes` | `mp4` | Comma-separated file extensions. Use `mp4,webm` to allow WebM as well. |
| `MaxVideoWidth` / `MaxVideoHeight` | 640 / 360 | Maximum video texture dimensions |
| `MaxVideoFps` | 60 | Frame rate limit |

If an MP4 fails to open on a Mac, try a direct WebM file with VP8 video and Vorbis audio. Check that the server allows `webm` first. The file must be reachable from each client.

## Client Config

| Setting | Default | Description |
|---|---|---|
| `EnableMediaLocally` | `true` | Opt out of all media locally |
| `ClientMasterVolume` | `0.5` | Scale all media audio |
