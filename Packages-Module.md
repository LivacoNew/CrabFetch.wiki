The `packages` module displays the number of packages installed on your system from all the package managers you have installed. It compiles together each entry's format as one line.

### Using
Insert into the `modules` array.

### Configuration
- `title` -> (String) The module title. 
- `format` -> (String) The format per package manager. Check below to see available placeholders.
- `ignore` -> (String Array) A list of package managers to ignore.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `separator` -> (Optional/Char) Override the separator to be used.

##### `format` placeholders;
- `{manager}` -> The name of the package manager.
- `{count}` -> The count of packages from this manager.


##### Default Configuration
```
[packages]
title = "Packages"
format = "{count} ({manager})"
ignore = []
```


### Example
```
modules = [
    "packages"
]

[packages]
title = "Packages"
format = "{count} ({manager})"
ignore = ["flatpak"]
```