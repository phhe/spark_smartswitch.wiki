# Baisc Concept of the configuration script

In the file SmartSwitchConfig.json you can associate buttons with desired actions.

There is a python script that generates C code.

Basically you can execute every piece of C code from here. The main idea is to have some client plugins within the clients folder.

From here on, for the python script to work, you have to follow strict naming rules:

1. every client es below clients/
2. every clients .h file is placed in a folder clients/CLASSNAME
3. every clients header must be named as the class described in it

# Adding devices

If you want to add a device add it in the "devices" dictionary of the .json file.
Here the following rules have to be applied:

1. Device name must contain exactly one "_"
2. The "_" seperates a unique identifier and the class name: foobar_CLASSNAME


For configuration of IP and Port you can specifiy them in a dictionary. If you do so, you have to implement setIP() and setPort() accordingly.

# Associating actions to events

Within the "btns" dict you can associate any C code with the defined Actions a user can perform on a button.

You can also call methods of your devices specifided above. 
To do so just call for example: foobar_CLASSNAME.someMethod();

ATTENTION: Semicolons are needed, this allows you to associate more than one command with an event.


