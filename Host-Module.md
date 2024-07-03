The `host` module displays whatever your computer's "host" is, typically either your laptop's model name, or motherboard's name. 

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `format` -> (Optional/String) The format used to display the module. Only contains a singular `{host}` placeholder.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `seperator` -> (Optional/Char) Override the separator to be used.


##### Default Configuration
```
[host]
title = "Host"
```


### Example
```
modules = [
    "host"
]

[host]
title = "Host"
format = "Running on {host}"
```