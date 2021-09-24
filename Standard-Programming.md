![](menu-standard.png)

***

# Standard Programming
Most of these standard programming blocks are documented in the [Blockly](https://github.com/google/blockly/wiki) wiki. The Pleora Plug-in Designer blocks are somewhat different because the program (plug-in) that is created is a Python class rather than a simple program. This means that in addition to regular locally scoped variables there are also class variables which can be accessed anywhere within the code. Methods are used rather than functions which means that they will always have access to the class variables which have been created.  

***

## Class Methods

To create a new method, simply drag the chosen method into the workspace and set its name. This will dynamically create a block which can be used to call that method.  
![Methods flyout](methods-flyout.png)  

After creating a method it is possible to add inputs (arguments or parameters) to it by clicking the 'gears' icon. This shows a mini workspace where new inputs can be dragged into the inputs block and renamed.  
![Method inputs](methods-arguments.png)  
Adding inputs in this way will modify the calling block such that variables or constants can be provided as input.  
![Method calling](methods-calling.png)  

Methods also have a useful context menu. In addition to the generic entries there are two additional ones which allow the creation of a 'getter' for the argument variables as well as the creation of a block to call the method.  
![Method context menu](methods-context-menu.png)

***

### Method With No Return
![Method no return](methods-no-return.png)  
Method which has no return value.

***

### Method With Return
![Method return](methods-return.png)  
Method which will return a value to the caller.

***

### Method Conditional Return
![Method conditional return](methods-cond-return.png)  
When used in a method this block will allow an early return based on some condition.

***

## Class Variables

The class variable menu or 'flyout' is dynamically populated with all the class variables in use. Class variables can be created with the 'Create Class Variable' button which will prompt the user for a name. Certain other blocks will implicitly create class variables. For example, the Plug-in Control Items will create class variables for storing user input.
![Class variable flyout](cVar-flyout.png)  

The dropdown in a class variable allows selection of the variable of interest so it does not need to be set when initially dragged into the workspace. The dropdown also has additional options for renaming and deleting the variable.
![Class variable dropdown](cVar-dropdown.png)  

***

### Class Variable Set
![Class variable set](cVar-set.png)  
Set the value of a variable. This block has a context menu which will create a corresponding 'get' block.
![Class variable set context](cVar-set-context.png)  

***

### Class Variable Get
![Class variable get](cVar-get.png)  
Get the value of a variable. This block has a context menu which will create a corresponding 'Set' block.
![Class variable get context](cVar-get-context.png)  
