The `gpu` module displays information such as your GPU's name, vendor and memory. 

### Using
Insert into the `modules` array.

### Configuration
- `method` -> (String) The method used to find GPU info, see below for more details. 
- `cache` -> (Bool) Whether to cache the information, only recommended for if your using the `glxinfo` method. See below for more details. 
- `title` -> (String) The module title. 
- `title_color` -> (Optional/String) Override the title color to be used.
- `title_bold` -> (Optional/Bool) Make the title bold.
- `title_italic` -> (Optional/Bool) Make the title italic.
- `seperator` -> (Optional/Char) Override the separator to be used.
- `use_ibis` -> (Optional/Bool) Override whether to display in 'ibibytes instead of 'gabytes.
- `format` -> (String) The format used to display the module. Check below to see available placeholders.

##### `method` and `cache`
TODO

##### `format` placeholders;
- `{vendor}` -> The name of the GPU's vendor, e.g AMD or Intel.
- `{model}` -> The name of the GPU's model, e.g Radeon RX 7700.
- `{vram}` -> The amount of virtual memory the GPU has.


##### Default Configuration
```
[gpu]
method = "pcisysfile"
cache = false

title = "GPU"
format = "{vendor} {model} ({vram})"
```


### Example
```
modules = [
    "gpu"
]

[gpu]
method = "pcisysfile"
cache = false

title = "Graphics"
format = "{vendor} {model}"
```