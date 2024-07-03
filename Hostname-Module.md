The `hostname` module displays your computer's hostname as well as the currently signed in user.

### Using
Insert into the `modules` array.

### Configuration
- `format` -> (String) The format used to display the module. Check below to see available placeholders.
- `title` -> (Optional/String) The module title, technically required but set by default to be empty.
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `seperator` -> (Optional/Char) Override the separator to be used.

##### `format` placeholders;
- `{hostname}` -> The hostname of the computer.
- `{username}` -> The username of the currently signed in user.


##### Default Configuration
```
[hostname]
format = "{color-brightmagenta}{username}{color-white}@{color-brightmagenta}{hostname}"
```


### Example
```
modules = [
    "hostname"
]

[hostname]
format = "{hostname}"
```