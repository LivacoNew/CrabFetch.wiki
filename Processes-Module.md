The `processes` module displays the total number of processes on your system currently.

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `separator` -> (Optional/Char) Override the separator to be used.
- `format` -> (Optional/String) The format used to display the module. Only contains a singular {count} placeholder.


##### Default Configuration
```
[processes]
title = "Total Processes"
```


### Example
```
modules = [
    "processes"
]

[processes]
title = "Total Processes"
```