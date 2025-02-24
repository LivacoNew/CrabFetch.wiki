The `icontheme` module displays your GTK _icon_ themes, by reading them from your configuration files.

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `format` -> (String) The format used to display the module. Check below to see available placeholders.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `separator` -> (Optional/Char) Override the separator to be used.

##### `format` placeholders;
- `{gtk2}` -> The GTK2 set theme.
- `{gtk3}` -> The GTK3 set theme.
- `{gtk4}` -> The GTK4 set theme.


##### Default Configuration
```
[theme]
title = "Icons"
format = "Gtk3: {gtk3}  Gtk4: {gtk4}"
```


### Example
```
modules = [
    "icontheme"
]

[theme]
title = "Icons"
format = "{gtk3}"
```