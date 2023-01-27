# Custom Script Blocks
These blocks are used to load custom Python code scripts into plug-in projects and plug-in’s. When added to a plug-in project, it will be exported as part of the plug-in project. When importing a plug-in project with custom code blocks and custom scripts as part of the project, if the custom script exists on the system running eBUS Studio, it will perform a check and leverage the custom script as part of eBUS Studio’s repository. If the custom script does not exist on the eBUS Studio system, it will import the custom script and install the necessary/missing dependencies on the system for the user during the import process. For eBUS Studio runtime, if a custom script/custom code block is part of the plug-in project, the custom code will be imported and run locally from the plug-in project itself and the missing dependencies will also be installed as part of the import process. For plug-in’s which are exported with custom scripts, the custom code script will be exported alongside the plug-in itself. When importing a plug-in the custom code script will be run locally to the plug-in and any missing dependency on the system will be installed during the import process.

***

## Custom Code
From the Blockly workspace you can upload custom code by accessing the Script Library dialog. The custom code must follow a certain format/template to work:

```python
# Filename: my_custom_code.py

# Imports as needed
import math

# Globals/Consts as needed
MAGIC_NUMBER = 123

# Required! Init function
def my_custom_code_init(params_in):
    (arg1, arg2, <...>, argN, *overflow) = params_in
    # Continue Python code.

# Required! Normal run function 
def my_custom_code(params_in):
    (arg1, arg2, <...>, argN, *overflow) = params_in
    # Continue Python code...

    # You can return anything here. As an example here we return a list containing the success flag and a message.
    # This list can later be destructured/unpacked to access the flag and message so it can be used in the plug-in project.
    return [True, "Ok"] 

# Optional. Other functions to support your custom code.
def extra_function():
    # Do some extra functions
    pass

```

Note that the required function names contain the name of the file. This format is required to run the custom code from your Plug-in Projects.

***

## Custom Code Init
![custom_code_init](https://user-images.githubusercontent.com/36278576/214602632-950d15db-287b-4018-bf22-5e496dccc41a.png)

This block is used to pass initialization data/information into the custom code, note that this can be especially handy for initializing services, if needed. The input field is typically a list of arguments that are used with the function call. For example, in the image above would result in python code: `plc_light_set_init([1, "init_data", False])`

***

## Custom Code Run
![custom_code_run](https://user-images.githubusercontent.com/36278576/214602660-5e9ce2df-50be-4f16-8704-817481481522.png)

This block invokes the custom code function in the custom code file. Similar to the "Custom Code Init" block, the input field is used the same way. The resulting code here would be: `plc_light_set([0, "data", True])`

The output can be put into a variable and used as needed in your plug-in project. See the example code snippet above for usage.

***