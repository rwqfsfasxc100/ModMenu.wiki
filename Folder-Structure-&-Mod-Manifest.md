# Mod Manifest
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