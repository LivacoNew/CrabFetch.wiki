One of CrabFetch's goals is to be as configurable as possible, and such this page will explain to you how to do such thing.

## Generating the Config File 
CrabFetch will generate a default config file if you run `crabfetch -g`  
This will place a config file in one of two places;
- `$XDG_CONFIG_HOME/CrabFetch/config.toml`
- Or, if $XDG_CONFIG_HOME isn't set `$HOME/.config/CrabFetch/config.toml`

If you want to figure it out for yourself, you can also just manually make the files if you choose so.

## Basic Configuration
The config file is written in TOML. The top "modules" array defines what modules to display in what order.
You can type any of the accepted modules in the comment above it. You can also use;
- `underline:{length}` to make a "underline" of dashes e.g `underline:10`
- `segment:{name}` to make a segment, well moreso kind of a "header".

Below that you can also define the "seperator", which separates the modules name from it's value, as well as some more default formatting options.

## ASCII Configuration
By default the ASCII will get set automatically depending on your distro and if the ASCII is included in CrabFetch. If your distro's ASCII doesn't work, make a issue and I'll add it in.  
If you want to set your ASCII to something else, you can make the file `.config/CrabFetch/ascii` and place your own ASCII art in there. This will override the ASCII and drop in [whatever you place in](https://i.imgur.com/jmtzSef.png).