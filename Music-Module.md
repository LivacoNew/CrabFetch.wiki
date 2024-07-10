> [!WARNING]
> This module must be built with the `music` feature enabled in cargo (already done in all pre-compiled releases).  
> As well as this, you must have `dbus` installed on your system which requires the systemd init system. You can check this using the "init system" CrabFetch module.  
>
> If your not sure of any of this, just try to use the module anyway as it's highly likely your running these two, as alternatives are typically on power user distros.
>

The `music` module displays your currently playing music as requested from your music player of choice.  
Your music player must support the "mpris" d-bus standard (most do).

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `format` -> (String) The format used to display the module. Check below to see available placeholders.
- `player` -> (String) The player CrabFetch will try to request from. Check below for a list of known goods.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `seperator` -> (Optional/Char) Override the separator to be used.

##### `format` placeholders;
- `{track}` -> The currently playing track.
- `{album}` -> The currently playing album.
- `{track_artists}` -> The artists of the current track.
- `{album_artists}` -> The artists of the current album.

#### `player` known-good values.
- `spotify`
If you know of any other good values, please let me know about them! I only use Spotify so I can only test with that.


##### Default Configuration
```
[music]
title = "Music"
format = "{track} by {track_artists} ({album})"
player = "spotify"
```


### Example
```
modules = [
    "music"
]

[music]
title = "Music"
format = "{track} on {album}"
player = "spotify"
```