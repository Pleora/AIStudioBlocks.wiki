![](menu-foundation.png)

***

# Plug-in Foundation Blocks
These are the foundation blocks which form the entry points, interface and overall structure of your plug-in. They represent internal and external interfaces specific to plug-ins.

***

## Plug-in Feature Initialization
These blocks are 'one of a kind' blocks of which there can be only one active in a workspace at a time.

***

### Source Init
![](PIFI-source-init.png)  
This is executed when your plugin first loads and can be used to initialize variables or any other one time code which needs to run. On a multi-source device this will run once per source.

***

### Plug-in Control
![](PIFI-plugin-control.png)  
This block contains the plug-in control interface items in the menu below.

***

### Process 'img'
![](PIFI-process-img.png)  
This is the main entry point for image processing. There is a special variable called 'img' which is the frame captured by the camera. When this block of instructions finishes, whatever is in the img variable will be transmitted.

***

### Setup GPIOs
![](PIFI-setup-gpio.png)  
Use this block for GPIO init blocks to initialize the GPIO pins on the device. Currently only Jetson is supported.

***

## Plug-in Control Items
Blocks used to create a plugin control interface. On a GigEVision device such as the Pleora AIGateway they become GenICam nodes.

***

### Create ROI
![](PICI-create-ROI.png)  
This block creates four plug-in control nodes for x, y, width and height and stores them as class variables. Change the default 'window' to another name to customize these variables. A fifth dynamic variable is created which is a rectangle object that can be used for various drawing and cropping functions. Use the numeric fields to set an initial value.

***

### Create Color
![](PICI-create-color.png)  
This block creates three plug-in control nodes for the components of a color and stores them as class variables. Change the default 'color' to another name to customize these variables and optionally change the color space for RGB or HSV. A fourth dynamic variable is created which is a color object that can be used for various drawing and filtering functions. Use the numeric fields to set an initial value.

***

### Plug-in Control Feature
![](PICI-plugin-control-feature.png)  
This is a generic plug-in control feature which can have various types such as integer, string, float, enum or command. Changing the 'name' creates a class variable in which the chosen value will exist for all types except command. Description and range should be set for constraints and by checking the 'Change Action' box it is possible to run arbitrary code when the value is changed. The layout of this feature changes depending on the type. For example an enum feature ![](PICI-feature-enum.png)  
will have space for enum items and a command feature will require the execution of some action. ![](PICI-feature-command.png)

***

### Enum
![](PICI-enum.png)  
Enum entries are only meant to go inside a feature block of type enum. They should have both numerical and text values. The numerical values must be unique.

***

## Image Handling
Blocks which are used to load, save and list images from the device the plugin is running on.

***

### Save Image
![](ImH-save-image.png)  
This will save the image stored in the variable selected by the dropdown with the name specified. By default it will be saved in the 'templates' folder of generic images but if 'class' is specified it will be saved under 'classes/class name' such that it can be used for AI classifier training. When doing this it is usually desirable to set the target project to an AI Classifier project. If 'date suffix' is checked a date will be appended to the filename to ensure unique naming.

***

### List Images
![](ImH-list-images.png)  
Returns a list of image names. If class is not specified this is the contents of the 'templates' folder otherwise the contents of the 'classes/class name' folder.
***

### Load Image
![](ImH-load-image.png)  
Attempt to load an image from the templates folder or, optionally, from an image class folder. The image is returned 'as is' by default but a conversion to BGR or grayscale may optionally be specified with the dropdown.

***

## GPIO Control
These blocks are used for GPIO control.

***

### GPIO Init
![](GPIO-init.png)  
These blocks are for initializing GPIO pins and must only be used in the 'Setup GPIO' block. The pin number can be selected and whether or not to detect events. If events are to be detected several other options are presented.  IMPORTANT: the various GPIO blocks below will only have pins available which have been initialized with a GPIO Init block.
![](GPIO-init-event.png)  
Rising, falling or both edges may be detected, debounce can be set and an event action can be created which will be triggered when the event is detected. If output is selected the user may set the initial value to be asserted on this pin.
![](GPIO-init-output.png)  

***

### GPIO Read
![](GPIO-read.png)  
Return the current value of an input pin. The return value is a GPIO State object but can be used as a truth value or as zero or one.

***

### GPIO Write
![](GPIO-write.png)  
Write a value to an input pin. The value should be a GPIO State block.

***

### GPIO Event
![](GPIO-event.png)  
This block will return True or False depending on whether an event has been detected on a pin. Once called the event state will be cleared.

***

### GPIO Wait
![](GPIO-wait.png)  
**CAUTION** This block will wait for an event but can wait forever if a timeout is not set. Use with caution in the image processing pipeline.

***

### GPIO State
![](GPIO-state.png)  
This is an object representing the value of a GPIO, either high or low. Programmatically these will be zero or one.
