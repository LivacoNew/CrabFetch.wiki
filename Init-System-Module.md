The `initsys` module displays your system's init system.

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `seperator` -> (Optional/Char) Override the separator to be used.
- `format` -> (Optional/String) The format used to display the module. Only contains a singular {initsys} placeholder.


##### Default Configuration
```
[initsys]
title = "Init System"
```


### Example
```
modules = [
    "initsys"
]

[initsys]
title = "Init System"
```