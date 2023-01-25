# Custom Script Blocks
These blocks are used to load custom code into plug-in projects.

Note: This section is still a WIP.

***

## Uploading custom code
From the Blockly workspace you can upload custom code. The custom code must follow a certain interface to work:

```python
# Filename: my_custom_code.py

# Imports as needed
import math

# Globals/Consts as needed
MAGIC_NUMBER = 123

# Required! Init function
def my_custom_code_init(params_in):
    (arg1, arg2, <...>, argN, *overflow) = params_in
    # Continue Python code

# Required! Normal run function 
def my_custom_code(params_in):
    (arg1, arg2, <...>, argN, *overflow) = params_in
    # Continue Python code

# Optional. Other functions to support your custom code.
def extra_function():
    # Do some extra functions
    pass

```

Note that the required function names contain the name of the file. This format is required to run the custom codes from your Plug-in Projects.

TODO

***

## Custom Code Init
![custom_code_init](https://user-images.githubusercontent.com/36278576/214602632-950d15db-287b-4018-bf22-5e496dccc41a.png)

This block is used to pass initialization into the custom code, handy for initializing services, if needed. The input field is typically a list of arguments that are used with the function call. For example, in the image above would result in python code: `plc_light_set_init([1, "init_data", False])`

TODO

***

## Custom Code Run
![custom_code_run](https://user-images.githubusercontent.com/36278576/214602660-5e9ce2df-50be-4f16-8704-817481481522.png)

This block invokes the custom code function in the custom code file. Similar to the Init block, the input field is used the same way. The resulting code here would be: `plc_light_set([0, "data", True])`

TODO

***