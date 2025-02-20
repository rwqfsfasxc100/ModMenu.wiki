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

[Next page](https://github.com/rwqfsfasxc100/ModMenu/wiki/Translation-Keys)