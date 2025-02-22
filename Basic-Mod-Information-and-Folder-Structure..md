# Mod Information
The mod menu looks for two files for additional information regarding a file: The mod.manifest file to handle mod info and links, and an icon.stex file for the mod's icon.
## Mod Manifest
An important part of utilizing the mod menu involves sorting out a mod manifest file. This file is useful even if you do not have a config menu to implement, and allows seamless integration with it's other features. An example one is provided that shows everything needed in it. All 14 keys are needed for it to work properly, so if you aren't using one, having it set to "" is perfectly fine.

the minimal layout goes as follows:
```
[package]

id="test.ExampleModConfigMod"
name="Example ModMenu Config Mod"
version="1.0.0"
description="A demonstratory mod to get to grips with adding info to the Mod Menu"
group="testing"
github_homepage="https://github.com/example/repo/"
github_releases="https://github.com/example/repo/releases/"
discord_thread="https://discord.gg/dv/"
nexus_page="https://www.nexusmods.com/dvringsofsaturn/mods/"
donations_page="https://example.url"
wiki_page="https://example.url"
custom_link="https://example.url"
custom_link_name="Example url for the custom link"
```
the quotes are left out from the example provided for ease of reading for this page. if you plan on using this, I would highly recommend reading them first.

## Mod Icon
The mod icon requires a little bit of an extra process, however is almost completely identical to the process for a custom config icon. 

Specifications
* Image Size: the mod menu scales the images to work with a resolution of 128x128. There's nothing preventing you from using different scales, just do note that it does not take any differences into account, and will scale it as if it were 128x128, which may cause it to overlap if it is too big.
* Image Name: the mod menu checks for a file that starts with icon and ends with `.stex`. This is to provide a consistent check for the file's existance, and allows to check for different formats.

First, you need to import your image file into the godot editor to create the necessary information. It checks specifically for a streamed texture (`.stex`), which allows for multiple formats, and the editor will generate for you. Once you've put the icon into the folder, and have opened the project in the Godot editor, it should generate a `.import` file next to it. 

![image](https://github.com/user-attachments/assets/943f29d0-3d0b-4e65-a413-40f951f4b7ef)

Once the editor has created this file, you'll want to go to the `.import` folder of the project's folder. You may need to enable a view hidden folder tag in your file explorer program, as many operating systems mark a folder that starts with a full stop as a system folder, and hides it. Once you've found and opened this folder, and sorting by most recent, one of the newest files should be a file with the icon's full file path, followed by some random characters, and then followed by `.stex`. Copy this file to your mod's folder.

![image](https://github.com/user-attachments/assets/e0f4ae74-24c7-444f-8145-7c9c86b04161)

Once this file has been copied over, open the `.import` file for the icon, and replace every instance of .import with the mod folder's name.

![image](https://github.com/user-attachments/assets/5d1fc85b-d969-4c47-b6dc-528650bda3b5)

You can check the example mod for how this should look.

# Folder Structure

When it comes to the config implementation, the Mod Menu is very specific on a few things, especially revolving around folder structure, so it is a good idea to understand what it looks for.

The structure for required files looks something like this:
* ModFolder
  * ModMain.gd
  * ModMenu
    * button
      * ModFolder.tscn

These two files (ModMain.gd and ModFolder.tscn) have to be laid out exactly as shown. The .tscn file has to have a filename exactly that of the parent folder to the ModMain.gd file, as this is what it determines as the button source. It is specific, so include all characters (spaces, unicode, etc).

Outside of these two files, you can build the rest of the mod around them however you like, and using whatever names you want, as these two are the only two files whose names should be kept strictly to this convention, however I have kept the menu scene nearby the button scene in this example for convenience, as well as it being how I set it up for Derelict Delights (it's the mod I took the example code from, so it'll look similar to that mod.)

[Next page](https://github.com/rwqfsfasxc100/ModMenu/wiki/Implement-the-Compatibility-Button)