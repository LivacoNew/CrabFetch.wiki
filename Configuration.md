# Generating the Config File 
CrabFetch will generate a default config file if you run `crabfetch -g`  
This will place a config file in one of three places;
- `$XDG_CONFIG_HOME/CrabFetch/config.toml`
- Or, if $XDG_CONFIG_HOME isn't set `$HOME/.config/CrabFetch/config.toml`
- Or, if you specify the `--config` argument it will place it in the specified path.

If you want to figure it out for yourself, you can also just manually make the files if you choose so.

# Configuration Basics
The config file is written in TOML. It's recommended you use some form of code editor just to make life easier, but any regular ol' text editor will do the trick as well.

## Base Configuration
The top "modules" array defines what modules to display in what order. You can either refer to the comment above that array to see what you can add, or refer to a module's specific wiki page in order to see how to use it.

Underneath that you'll find several "global" configuration options, that let you control how CrabFetch displays and formats certain things e.g separator characters and inline modules. For the most part the config file will keep you right with comments (those lines that start with `#`).

### Using Colors
Colors in regular texts like separators or module formats (talked about later) can be used by using a placeholders like `{color-green}`, replacing it with your color of choice.
You can select from the following colors;
- Black `{color-black}`
- Red `{color-red}`
- Green `{color-green}`
- Yellow `{color-yellow}`
- Blue `{color-blue}`
- Magenta `{color-magenta}`
- Cyan `{color-cyan}`
- White `{color-white}` 
- BrightBlack `{color-brightblack}`
- BrightRed `{color-brightred}`
- BrightGreen `{color-brightgreen}`
- BrightYellow `{color-brightyellow}`
- BrightBlue `{color-brightblue}`
- BrightMagenta `{color-brightmagenta}`
- BrightCyan `{color-brightcyan}`
- BrightWhite `{color-brightwhite}` 
- Clear `{color-clear}`

### ASCII Configuration
By default the ASCII will get set automatically depending on your distro and if the ASCII is included in CrabFetch. If your distro's ASCII doesn't work, make a issue and I'll add it in.  
If you want to set your ASCII to something else, you can make the file `.config/CrabFetch/ascii` and place your own ASCII art in there. This will override the ASCII and drop in [whatever you place in](https://i.imgur.com/jmtzSef.png).  
  
You can also make the ASCII use [bands of color in the colors array](https://i.imgur.com/yFTF256.png). Unlike other color placeholders, if you wish to use a "bright" color, you must seperate the "bright" and color with a underscore; e.g `bright_blue`

### Percentage Color Configuration
You can modify the "percentage_color_thresholds" array to set colors for percent values in output.
Each entry should be a string with the format "{percentage}:{color}". For example, the default config;
```toml
percentage_color_thresholds = [
    "75:brightgreen",
    "85:brightyellow",
    "90:brightred"
]
```


## Module Configuration
All modules require two variables; title and format.
- `title` dictates the title of the module. If empty, the title and separator will be left out.
- `format` is the output of the module. Placeholders for this are typically placed in the above comment in the config.

If `format` is missing, it means it's just a single placeholder being placed into the format. You can still override this if you wish.  
You can also place color placeholders in `format`, e.g the default hostname format;
```toml
format = "{color-brightmagenta}{username}{color-white}@{color-brightmagenta}{hostname}"
```

Some modules may have their own required variables too. If this is the case they will be present and explained in the config comments.

You can also override some generic arguments per module, including;
- `title_color`, `title_bold` and `title_italic`
- `seperator`
- `decimal_places` (sometimes)

These will only be used for that one module and no more. Simply place them in with the rest of the module's section.







Each module may have one of these two ways to configure it;

## Inline Options
Inline options are added when your adding it into the `modules` array in your `config.toml`.  
They are done by adding a `:` followed by the option. For example, to add a underline of 10 spaces; `underline:10`

## Configuration
This is done in a separate designated area in the config file. For example, the `gpu` module's looks like this;
![image](https://github.com/LivacoNew/CrabFetch/assets/51921257/52df9691-cc13-4f7d-b5ea-f0ae32361f03)
  
The required options are added in by default, however you may find additional optional fields in that module's page. You can simply add the field back in and set it.