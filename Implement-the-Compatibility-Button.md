# Creating the Config Button and Scenes

From here on out, everything referenced will be taken from the example mod as a template. The same should work for your own stuff, just renaming all involved files and names and it should work. If you have any issues with setup, feel free to ask me in this mod's [Discord thread.](https://discord.com/channels/426287934870781952/1338689985737392229)

First step to gettin the button up and running is to load the scene in the editor. It should look very similar to this:

![image](https://github.com/user-attachments/assets/b6122246-f2cd-4b3b-a94e-18f3cd427c39)

The button is comprised of three parts: the button, the sprite, and the menu instance. We'll focus on the button and sprite for the meantime, and we'll come back to this later once the menu portion has been dealt with.

Clicking on the Example Mod Menu Config node will select the button, and cause the button's UI parts to be highlighted, as well as display the variables of the button in the inspector window. It should look like this:

![image](https://github.com/user-attachments/assets/397f062d-0693-4985-aff1-c8004cc593d7)

Notice the "recycle" arrow next to the flat variable, this indicates a change from the default for this type of node. If you're copying the files, you shouldn't have too much of a problem with these, but if you're recreating from scratch, the variables changed are as follows:
* Button
  * Flat: true
* Control
  * Margin
    * Left: 831
    * Right: 896
    * Bottom: 65
  * Rect
    * Position: 831x, 0y
    * Size: 65x, 65y
    * Min Size: 65x, 65y
    * Pivot Offset: -30x, -45y
  * Hint
    * Tooltip: MODMENU_HINT_HAS_CONFIG

These values dictate how the button is sized and displayed in the menu. They can be changed as you fit, but these are the settings that produce the usual results at the time of writing.

The next portion is the sprite, or the icon used for the config. Originally I used just a stock gear icon (the one packaged with the example mod) directly from the mod menu, but I decided to move the sprite to the config code to provide the ability to use custom sprites instead. The sprite size I used is a 64x64 image, but you can use any size, just be prepared to manually adjust the scale and position as it will scale accordingly.

To add your own sprite, first you want to copy the image of choosing into the mod's folder (anywhere will do, but to make locating it easy, somewhere sensible is a good choice as always). Head back to the editor to make sure the file is loaded and parsed. It should look something like this in the filesystem: 

![image](https://github.com/user-attachments/assets/0ec80c2f-0542-48d6-9e8b-d149a1122b43)

Next step is to open the folder in your file exploring application of choice. From the folder where you stored the image file, you'll want to open the file with the same name as the image with a `.import` file extention after it in your text editor of choice. 

![image](https://github.com/user-attachments/assets/47c883e6-5e01-4ff9-9f47-f6a85e0d6e0f)

Keep it in the editor for now, and go back to the file explorer. You'll now want to go to the topmost folder where the majority of the Delta-V code is. You'll want to go to the `.import` folder next to fetch a file we'll need. Depending on your operating system, application, and/or view settings, you may need to enable a "view hidden folder" setting, as folders starting with a `.` are typically hidden by the OS.

Once you've located the `.import` folder, you'll want to find a file with the same name as the image you just imported, just followed by a bunch of random characters then followed by the .stex file extension. You'll want to copy this file to the clipboard and then return to the folder where the original image is located.

![image](https://github.com/user-attachments/assets/8505645c-7fac-4500-be0f-096d7c3d8e0c)

Now you'll want to go back to your text editor with the `.import` file open. You'll likely see something very similar to this: 

![image](https://github.com/user-attachments/assets/ac2e3b0b-876c-4dc3-960e-0dc3192462e8)

This top part here is the focus for this segment. Assuming you copied the .stex file to the same folder as the image (you didn't have to, but it does make things easier), you'll want to change the part where it says .import to the folder the file is located at (res:// is the root folder for the filesystem of the game, basically the folder you're keeping the code in. It'll be relative to your mod anyway), once done it should look something like this: 

![image](https://github.com/user-attachments/assets/ec6515ff-b576-4fa6-9431-0d18f633f1a6)

The purpose of this is to make sure that the image the sprite node points to exists within the mod itself, as the image originally imports to your local drive only. It's normal for exporting a game, but considering you're exporting a small portion of code, you'll need to make sure it's contained within the folder.

Once that step is complete, you can go back to the editor. Click on the sprite node, then click on the texture property to expand it. It should look something like this: 

![image](https://github.com/user-attachments/assets/3a0a5243-d3a2-43ee-a27a-ea48a4d532f7)

![image](https://github.com/user-attachments/assets/f4d7515a-5123-4fab-a991-30d36f656858)

Once you've expanded the property, you can click the folder icon next to the `load path `property, and locate the stex image you copied to your mod folder to override it.

The next part is to instance the config menu part of the button. If you're starting from scratch, you'll need to skip ahead to the section on the config menu beforehand as it does require it to be built before adding it to the button.

To instance a scene, you'll want to right click the button node, then "instance child scene" 

![image](https://github.com/user-attachments/assets/adfb50e5-b2e3-4e23-819c-b69695aed2da)

This should bring up a menu that lists scenes. Search for the name of your scene file, and click open.

![image](https://github.com/user-attachments/assets/d2d2d133-a577-447b-bc43-8e0c7af664eb)

It should create a file similar to this one above, although do note that this screenshot is taken from further down the line, so don't be alarmed if it's different visually.

The next part is tp set the positioning of the window right. I find that these following (modified, remember the recycle icon) settings produce a good position, with the properties listed below:

![image](https://github.com/user-attachments/assets/e7b4a488-f06e-4b55-8303-5b60d1f387cc)

* Control
  * Margin
    * Left: -520
    * Right: 280
  * Rect
    * Position: -520x, 0y
    * Size: 800x, 750y

From here, pretty much the last part is setting up the script and signals. If the config menu doesn't already have a script, head to it's scene and add a script. You'll want to add the following code before anything:
```
extends Popup

func _ready():
	get_tree().get_root().connect("size_changed", self, "_on_resize")
	
func _on_resize():
	if visible:
		var viewportSize = get_parent().rect_size
		var size = rect_size
		rect_position = (viewportSize - size) / 2

func _on_Save_pressed():
	Settings.saveExample_Mod_Menu_Config_ToFile()
	Settings.restartGame()

func cancel():
	Settings.loadExample_Mod_Menu_Config_FromFile()
	Settings.saveExample_Mod_Menu_Config_ToFile()
	hide()
	refocus()
	
func refocus():
	if lastFocus and lastFocus.has_method("grab_focus"):
		lastFocus.grab_focus()
	else :
		Debug.l("I have no focus to fall back to!")

func _on_Cancel_pressed():
	cancel()
	
func _unhandled_input(event):
	if visible and event.is_action_pressed("ui_cancel"):
		
		cancel()
		get_tree().set_input_as_handled()
		

var lastFocus = null
```

![image](https://github.com/user-attachments/assets/4c3837bb-e53c-4d72-8ae4-5e936f994ea6)

Once that has been added, go back to the button scene, and click on the button node, then click the Node section to the right of the inspector panel. If there's a connection already set (as is displayed in the image), you'll want to right click it and then "disconnect". Next thing is to immediately double click the "pressed" signal, and it'll show a window like this: 

![image](https://github.com/user-attachments/assets/d31d803a-fbfa-4e97-a012-79b3f652bfd2)

You'll want to connect this signal with the config menu node you created earlier. It should automatically select it as it should be the only one with a script, but to double check make sure that it's connected. Once done, it should bring you to the script and have added a new function, labeled `func _on_<Button Node Name>_pressed():`. in place of the `pass` function, you'll want to put in this code instead: `popup_centered()`, which handles the opening of the config popup. 

This should be it for the button portion, the next section will go into the settings of the mod to prepare for the config menu.

# Settings Configuration
Adding configurations to your mod is probably the easiest part of this process, mainly considering that most of it is just copying lines of code and files around. The first part involves making additions to the ModMain.gd file.

Assuming you're using a Za'krin-derived modmain, such as the ones provided in both his guide and my guides, or a copy of a modmain from any mod made recently, all of the underlying stuff this part relies on should be dealt with mostly. With your modmain open, go to the bottom of the file (adding a few newlines if necessary, and make sure to remove indentation), and add these lines to it:
```
func loadSettings():
	l(MOD_NAME + ": Loading mod settings")
	var settings = load("res://Settings.gd").new()
	settings.loadExample_Mod_Menu_ConfigFromFile()
	settings.saveExample_Mod_Menu_ConfigToFile()
	modSettings = settings.Example_Mod_Menu_ConfigConfig
	l(MOD_NAME + ": Current settings: %s" % modSettings)
	settings.queue_free()
	l(MOD_NAME + ": Finished loading settings")
```
This is the script that handles a majority of the actual interaction between the config file and what gets changed. You may want to rename the functions `loadExample_Mod_Menu_ConfigFromFile `and `saveExample_Mod_Menu_ConfigToFile` as these are the functions used in a script we deal with later, and you do want to make them unique, however if you don't know what to name them to, leave it for later as it'll be dealt then.

THe next thing is to head to the top of the file, find where it has the `loadDLC()` function, and put these two lines before it. Make sure that they're properly indented:
```
installScriptExtension("Settings.gd")
loadSettings()
```
You may get an error with the first line if you didn't copy or create the Settings.gd file earlier, but don't worry as this will be sorted next.

If you didn't make or copy it, create a new script in the same folder as the ModMain.gd file, and have it labeled as Settings.gd. If you were getting errors on the last step, doing this should fix them.
Once created, you'll want to delete everything in it, and replace it with this:
```
extends "res://Settings.gd"

# Mod version
const Example_Mod_Menu_Config_VERSION = "1.0.0"

# Default config values
var Example_Mod_Menu_Config = {
	"mainToggles":{
		"NOTE -":"- These are some configs taken from the mod Derelict Delights, and are purely reference as to how they're handled",
		"addEquipment":true,
		"addEvents":true,
		"addAgenda":true,
	}, 
	"eventToggles":{
		"addDerelicts":true,
		"addNewNPCMiners":true,
		"addHabitatUnderConstruction":true,
	},
	"agendaToggles":{
		"addHistorian":true,
	},
}


var Example_Mod_Menu_ConfigPath = "user://Example_Mod_Menu_Config_settings.cfg"
var Example_Mod_Menu_ConfigFile = ConfigFile.new()

func _ready():
	loadExample_Mod_Menu_ConfigFromFile()
	saveExample_Mod_Menu_ConfigToFile()


func saveExample_Mod_Menu_ConfigToFile():
	for section in Example_Mod_Menu_Config:
		for key in Example_Mod_Menu_Config[section]:
			Example_Mod_Menu_ConfigFile.set_value(section, key, Example_Mod_Menu_Config[section][key])
	Example_Mod_Menu_ConfigFile.save(Example_Mod_Menu_ConfigPath)


func loadExample_Mod_Menu_ConfigFromFile():
	var error = Example_Mod_Menu_ConfigFile.load(Example_Mod_Menu_ConfigPath)
	if error != OK:
		Debug.l("Example Mod Menu Config: Error loading settings %s" % error)
		return 
	for section in Example_Mod_Menu_Config:
		for key in Example_Mod_Menu_Config[section]:
			Example_Mod_Menu_Config[section][key] = Example_Mod_Menu_ConfigFile.get_value(section, key, Example_Mod_Menu_Config[section][key])
	loadExample_Mod_Menu_ConfigKeymapFromConfig()

# No examples directly given for keybinds, check Za'krin's ZKY mod for references for this
func loadExample_Mod_Menu_ConfigKeymapFromConfig():
	for action_name in Example_Mod_Menu_Config.input:
		InputMap.add_action(action_name)
		for key in Example_Mod_Menu_Config.input[action_name]:
			var event = InputEventKey.new()
			event.scancode = OS.find_scancode_from_string(key)
			InputMap.action_add_event(action_name, event)
	emit_signal("controlSchemeChaged")
```
At this point, i would recommend changing the variable and function names from their paceholder names to something unique as to not conflict with other configs. An easy solution is to use the mod's name, plus your username if you like, as it should produce something that nothing else uses.
If you renamed the `loadExample_Mod_Menu_ConfigFromFile()` or `settings.saveExample_Mod_Menu_ConfigToFile()` files from earlier, you do need to make sure that the functions match up exactly, or else it will not work.

The JSON variable close to the front of the file is your configuration set, split into sections and keys. The values given here will be the defaults of your config, and will be what are registered by it. I used some values from Derelict Delights purely as an example here.

Once you have finished renaming the variables you can save both files and close them. This next step is likely the hardest and most time consuming process of this, so I would highly recommend copying the example config menu file, or at least closely studying how it's built, as rebuilding it from scratch is a process I am not going to go through here.

Once in the config menu scene, you'll want to focus on the tab nodes seen in the screenshot below (I have collapsed a majority of the node tree to make it more visible):

![image](https://github.com/user-attachments/assets/4359f39d-0d7e-45fc-b043-f388d0a76766)

These translate to actual tabs in the config, where different settings can be grouped together. It doesn't have to directly correlate to the sections in the Settings.gd file, however it may be easier to work with if you take that mindset.

Within each of these nodes are checkButton nodes, which act as basic toggles for stuff. You can do more advanced work with other nodes, but for the sake of simplicity, we'll deal with toggles.

![image](https://github.com/user-attachments/assets/fa5045e1-aee1-458c-8c11-6d449f6fd844)

To make more of these, I find that it's easiest to just duplicate and edit the variables after (right clicking on the node -> duplicate).

The three variables to focus on with these buttons are the `setting`, `section`, and `text `variables.

![image](https://github.com/user-attachments/assets/78e60f4c-18ce-47e7-a371-4ba4d9fefdd1)

These are the options used to determine which toggle does what. The setting variable tells what the setting name it is, the section is for which section it belongs in, and the text is the name the button uses. Note how it's in a tag-like format similar to the node names of the tabs, which is the translation keys that will be dealt with later. The settings and sections should correlate to the JSON in the Settings.gd file, and will toggle them appropriately.

Once you've added the tabs and buttons to your scene, the last part is to add another signal to the root node. Head to the popup node at the top, and once again click on the node tab to the right. You'll want to do a similar process to before by removing any signals, then double clicking on the `abount_to_show()` signal, then connecting it to the root node. It should look like this: 

![image](https://github.com/user-attachments/assets/21acbf1d-8cef-4a66-9976-a496ce6dcd62)

Double clicking on this connection should bring you back to the same script, where you're going to add the following code to replace the `pass` function:
```
	Settings.saveExample_Mod_Menu_Config_ToFile()
	lastFocus = get_focus_owner()
```
Once these are in place, you should be good to save and close the files.

# Translation Keys

As you may have seen earlier in the tutorial, several text elements use a translation key rather than a plain text description. This allows for several languages to be supported without needing to rewrite large portions of code. Luckily Za'krin's modmain scripts already include a service, so this will just be a usage to it. Translation files are stored in the i18n folder, and can be named however you desire, although naming it after the language is a good practice. In the case of this example mod, i18n/en.txt will be used. This file starts with a header stating the localization, and in this case with English, is "locale|en", but will differ for your specific language. The "|" key is used as a splitting key for differentiating the key from the translation as it's very uncommon for translated text, but any key could be used. I'll go into this more when the ModMain side of this is handled.

Pretty much each translation works on a newline with TRANSLATION|Translated text. This is done for each line, as shown in the example.

Once you have your translations written, head back to the ModMain.gd file to add them. Translations can be added either on initialization, or on ready. Loading them involves the `updateTL()`function. This has two arguments: relative translation path and deliminator character. The relative translation path the path to a specific translation file (for example, in our case it would simply be i18n/en.txt). the delim character is the character used to separate the key from the translation, and in out case is thr "|" key. the final function should look something like `updateTL("i18n/en.txt","|")`

![image](https://github.com/user-attachments/assets/3cf1a8f9-80c9-4370-b4e1-26d6e70530d3)

[Next page](https://github.com/rwqfsfasxc100/ModMenu/wiki/Mod-Manifest)