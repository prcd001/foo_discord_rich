# Discord Rich Presence Integration

![Rich Presence in Status](https://cdn.imgchest.com/files/4apc5vo5894.png)  
![Rich Presence in Profile](https://cdn.imgchest.com/files/4jdcv69vdb4.png)

This is a fork of foo_discord_rich, a component for the [foobar2000](https://www.foobar2000.org) audio player, which displays currently played track data via Discord Rich Presence.  

## Fork Changes
- elapsed time now uses Discord's new bar format
- able to display "top" or "middle" line in status (adjustable configuration)
- fix embedded artwork uploader failing on fresh installs when `foo_discord_rich\images` does not exist yet
- trim leading/trailing whitespace and newlines (`\r\n`) from custom artwork uploader stdout before sending URL to Discord
- detect `statusDisplayType` changes in `PresenceData::operator==` so status display mode updates immediately
- Spotify-style default preferences (`Middle` = `[%artist%]`, `Bottom` = empty, `Status` = `Middle Field`, `Art pin query` = `%album artist%|%album%`, dark fallback image, disabled small playback icon, disable presence when paused)

## Note
This has only been tested on 64-bit fb2k. A 32-bit version is available but it isn't tested.  
I'm neither competent at C++ nor writing fb2k components, I am just modifying their work.

Visit [the original homepage](https://theqwertiest.github.io/foo_discord_rich) for more info.
