# Getting started
This guide describes some basic points of developing a mod using the Magicka Expanded framework. This guide assumes some basic knowledge of Lua, how MWSE-Lua works, and how to develop a mod in MWSE-Lua.

## Referencing the Framework
The first step to use the framework is to reference the framework library in your MWSE-Lua script.

At the top of your script, reference the framework library by adding the following code:

This creates an object reference to the library. MWSE will retrieve the loaded library module and return a copy to the object. This allows you to call functions within the library through the object.

## Checking Framework Installation
Referencing the framework does not guarantee the framework is installed. You should always check that the framework is installed before attempting to use it. Below your reference to the framework library, add the following code:

This checks that the library object is not nil. If it is not nil, then it is installed and was loaded correctly. If it is nil, then the library was not loaded or is not installed for some reason. If this happens, the return prevents the remainder of the script from running.

## Claiming a Spell Effect ID

## Registering a New Spell Effect

## Registering a New Spell

## Distribution of Spells