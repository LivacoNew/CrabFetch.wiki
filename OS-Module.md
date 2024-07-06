The `os` module displays your Linux distribution's name and your Kernel version.  

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `format` -> (String) The format used to display the module. Check below to see available placeholders.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `seperator` -> (Optional/Char) Override the separator to be used.

##### `format` placeholders;
- `{distro}` -> The name of your distribution.
- `{kernel}` -> The kernel version running on your system.


##### Default Configuration
```
[os]
title = "Operating System"
format = "{distro} ({kernel})"
```


### Example
```
modules = [
    "os"
]

[os]
title = "Operating System"
format = "{distro} running {kernel}"
```