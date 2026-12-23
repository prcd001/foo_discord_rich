# Discord Rich Presence Integration

![Rich Presence in Status](https://cdn.imgchest.com/files/4apc5vo5894.png)  
![Rich Presence in Profile](https://cdn.imgchest.com/files/4jdcv69vdb4.png)

This is a fork of foo_discord_rich, a component for the [foobar2000](https://www.foobar2000.org) audio player, which displays currently played track data via Discord Rich Presence.  

## Spotify-like Look Out of the Box
Fresh installs of this fork are preconfigured to closely match Discord's native Spotify Rich Presence:
- **Artist under your username:** `Show status as` defaults to `Middle Field` (`[%artist%]`), so Discord shows `🎵 Artist` under your name in the member list.
- **Clean 2-line card:** `Top` = `[%title%]`, `Middle` = `[%artist%]` (uses track artist instead of `by Various Artists` on compilations), `Bottom` = empty.
- **No clunky overlays:** Small play/pause badge is disabled by default, fallback icon uses the dark foobar2000 image, and presence hides automatically when paused.
- **Live progress bar:** `Track duration` defaults to `Elapsed time`.
- **Compilation-friendly cover caching:** `Art pin query` defaults to `%album artist%|%album%` so multi-artist compilations upload their cover once per album.

### Enabling Embedded Album Art (Optional)
In **Preferences → Tools → Discord Rich Presence Integration → Advanced**, enable **Upload and display art** and set **Upload command** (e.g. uploading to Catbox with Python + `curl.exe`; `--noproxy *` avoids Catbox rejecting VPN/proxy IPs):

```text
python -c "import sys,subprocess; p=sys.stdin.read().strip(); q=chr(34); sys.stdout.write(subprocess.check_output(['curl.exe','--noproxy','*','-sS','-F','reqtype=fileupload','-F','fileToUpload=@'+q+p+q,'https://catbox.moe/user/api.php']).decode().strip())"
```

## Fork Changes
- elapsed time now uses Discord's new bar format
- able to display "top" or "middle" line in status (adjustable configuration)
- fix embedded artwork uploader failing on fresh installs when `foo_discord_rich\images` does not exist yet
- trim leading/trailing whitespace and newlines (`\r\n`) from custom artwork uploader stdout before sending URL to Discord
- detect `statusDisplayType` changes in `PresenceData::operator==` so status display mode updates immediately
- Spotify-style default preferences (listed above)

## Note
This has only been tested on 64-bit fb2k. A 32-bit version is available but it isn't tested.  
I'm neither competent at C++ nor writing fb2k components, I am just modifying their work.

Visit [the original homepage](https://theqwertiest.github.io/foo_discord_rich) for more info.
