The `underline` module adds a underline made of repeating characters. 

### Using
Insert into the `modules` array, in the following format;  
```
underline:{length}
```

Replace `{length}` with the length of the underline you wish.

### Configuration
- `underline_character` -> (Char) Allows you to set the character it repeats to make the underline. 

##### Default Configuration
```
underline_character = '―'
```

### Example
```
modules = [
    "underline:12"
]

underline_character = '-'
```