The `shell` module displays the name of your current shell.

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `format` -> (String) The format used to display the module. Check below to see available placeholders
- `show_default_shell` -> (Bool) Whether to use your default shell, opposed to your current one.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `seperator` -> (Optional/Char) Override the separator to be used.

##### `format` placeholders;
- `{shell}` -> The name of the shell.
- `{path}` -> The executable path of the shell.


##### Default Configuration
```
[shell]
title = "Shell"
format = "{shell}"
show_default_shell = false
```


### Example
```
modules = [
    "shell"
]

[shell]
title = "Default Shell"
format = "{shell}"
show_default_shell = true
```