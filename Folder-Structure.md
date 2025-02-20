The Mod Menu is very specific on a few things, especially revolving around folder structure, so it is a good idea to understand what it looks for.

The structure for required files looks something like this:
* ModFolder
  * ModMain.gd
  * ModMenu
    * button
      * ModFolder.tscn

These two files (ModMain.gd and ModFolder.tscn) have to be laid out exactly as shown. The .tscn file has to have a filename exactly that of the parent folder to the ModMain.gd file, as this is what it determines as the button source. It is specific, so include all characters (spaces, unicode, etc).

Outside of these two files, you can build the rest of the mod around them however you like, and using whatever names you want, as these two are the only two files whose names should be kept strictly to this convention, however I have kept the menu scene nearby the button scene in this example for convenience, as well as it being how I set it up for Derelict Delights (it's the mod I took the example code from, so it'll look similar to that mod.)

[Next page](https://github.com/rwqfsfasxc100/ModMenu/wiki/Creating-the-Config-Button-and-Scenes)