The `swap` module displays information about your Swap Space (a disk backup to RAM).  

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `format` -> (String) The format used to display the module. Check below to see available placeholders.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `separator` -> (Optional/Char) Override the separator to be used.
- `progress_left_border` -> (Optional/Char) The left border character of the progress bar.
- `progress_right_border` -> (Optional/Char) The right border character of the progress bar.
- `progress_progress` -> (Optional/Char) The character used to fill in the progress bar.
- `progress_empty` -> (Optional/Char) The character used to fill in empty space in the progress bar.
- `progress_target_length` -> (Optional/Number) The target length of the progress bar.
- `use_ibis` -> (Optional/Bool) Override whether to display in 'ibibytes instead of 'gabytes.
- `decimal_places` -> (Optional/Number) Override the decimal places to be displayed.

##### `format` placeholders;
- `{used}` -> The used swap in the system.
- `{max}` -> The total swap in the system.
- `{bar}` -> A "progress bar" display of the swap used/available.
- `{percent}` -> The percentage of swap used.


##### Default Configuration
```
[swap]
title = "Swap"
format = "{used} / {total} ({percent})"
```


### Example
```
modules = [
    "swap"
]

[swap]
title = "Swap"
format = "{used} used of {total} @ {percent}"
```