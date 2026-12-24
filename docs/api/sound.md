# Sound Playback

By default, you hear sounds at the screen or tablet that plays them. You can route sound to one or more [wired speakers](../guide/speakers). Speakers need air to be audible.

## Wired speakers

As of 1.1.3, you can pass `speakers`, `speaker_ids` or both in the options for `ss.play_sound`. If you're building a player with `type = "sound"`, put the same options in `props`.

```lua
local id, err = ss.play_sound("https://example.com/music.mp3", {
    speakers = {"console"}, speaker_ids = {ic.find("Main Speaker")}, loop = true, id = "radio"
})
if not id then print(err) end
-- Later, call ss.stop_sound("radio") to stop both speakers.
```

This plays at the console and the speaker labelled **Main Speaker**. Use `speakers = {0, 1}` for assigned pins. Both lists together accept up to 32 entries. The same selection works for built-in sounds and MP3, WAV or OGG files. Each player downloads the track once per playback, even if you have a speaker in every room. If the list is invalid or the chip can't find any of the speakers, the call returns `nil, "no_speaker"`.

## Playing Built-In Game Sounds

```lua
-- One-shot sound
ss.play_sound(ss.sounds.LogicOnBeep)

-- With options
ss.play_sound(ss.sounds.CompletedChime, { volume = 0.5 })

-- Looping sound with explicit id
ss.play_sound(ss.sounds.LogicOn, { loop = true, id = "alarm" })

-- Announcements
ss.play_sound(ss.sounds.alerts.Warning)
ss.play_sound(ss.sounds.alerts.IntruderAlert, { loop = true, id = "intruder" })
```

## Stopping Sounds

```lua
ss.stop_sound("alarm")       -- Stop a specific sound
ss.stop_all_sounds()          -- Stop all sounds on this device
```

## Remote Audio

Use a direct link to the audio file. The server needs media playback enabled (`AllowMediaPlayback = true`).

```lua
ss.play_sound("https://example.com/alert.wav", {
    volume = 0.7, loop = false, id = "web_sound",
})
```

## API Reference

| Function                    | Description                               |
| --------------------------- | ----------------------------------------- |
| `ss.play_sound(src, opts?)` | Returns the sound ID on success. Keep it if you want to stop the sound later. |
| `ss.stop_sound(id)`         | Stop a specific sound by id               |
| `ss.stop_all_sounds()`      | Stop all sounds on this device            |

### Options

| Option   | Type    | Default | Description                |
| -------- | ------- | ------- | -------------------------- |
| `speakers` | table | screen | Numeric pin indices supported by the host, plus `"console"` for the screen |
| `speaker_ids` | table | none | Device reference IDs from `ic.find()`, `ic.find_all()` or `device_list()` |
| `volume` | number  | 1.0     | Volume (0..1)              |
| `loop`   | boolean | false   | Loop the sound             |
| `id`     | string  | auto    | Explicit id for later stop |

## Built-In Sounds (`ss.sounds`)

**UI feedback:** `ActivateButton`, `SwitchOn`, `SwitchOff`, `DialTurn`, `CompletedChime`, `DirectionNextButton`, `DirectionPreviousButton`, `Label`, `LabelConfirm`, `LabelCancel`

**Logic / IC:** `LogicOnBeep`, `LogicOffBeep`, `LogicError`, `LogicOn`, `LogicOff`, `LogicRead`, `LogicWrite`, `LogicMath`, `Error`

**Mechanical:** `LeverDown`, `LeverUp`, `ThrottleLeverDown`, `ThrottleLeverUp`, `PipeDeviceOn`, `PipeDeviceOff`, `PipeValveOn`, `PipeValveOff`, `PipeFail`, `PipeLeak`, `PipeDamage`, `ShutterOpen`, `ShutterClose`, `ShutterOpenStop`, `ShutterCloseStop`, `VentInwards`, `VentOutwards`, `DeviceExport`, `DeviceImport`, `WrenchOneShot`, `ScrewDriverOneShot`, `Splice`, `DryFire`

**Power:** `ApcOpen`, `ApcClose`, `ApcOn`, `ApcOff`, `ApcCharged`, `ApcDischarged`, `ApcCharging`, `ApcDischarging`, `ElectricalFailure`

**Environment:** `AtmosphereFireStart`, `AtmosphereFire`

**Storage:** `StorageLockerOpen`, `StorageLockerClose`, `StorageLockerSmallOpen`, `StorageLockerSmallClose`, `CornerLockerOpen`, `CornerLockerClose`, `ChuteBinOpen`, `ChuteBinClose`, `EggCartonOpen`, `EggCartonClose`

**Misc:** `BobbleHead`, `CapsuleImpact`

## Announcements (`ss.sounds.alerts`)

`Danger`, `Warning`, `Alert`, `IntruderAlert`, `SystemFailure`, `Welcome`, `MalfunctionDetected`, `HaltWhoGoesThere`, `FireFireFire`, `StormIncoming`, `Depressurising`, `Pressurising`, `AirlockCycling`, `PowerLow`, `PressureHigh`, `PressureLow`, `TemperatureHigh`, `TemperatureLow`, `PollutantsDetected`, `HighCarbonDioxide`, `RocketLaunching`, `LiftOff`, `TraderIncoming`, `TraderLanded`, `Floor`, `One`, `Two`, `Three`, `Four`, `Five`, `Alarm1`–`Alarm12`, `Music1`, `Music2`, `Music3`
