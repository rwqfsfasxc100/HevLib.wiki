This file stores information on buttons that are to be added to the save options buttons added via this library. It allows for buttons that open save-specific menus to be added without causing problems with other mods that modify the title screen's save button container.

All data stored within this file is contained within an array, stored through the `SAVE_BUTTONS` constant.

#### Properties
Considering there's several properties that are used by different settings, all properties are listed in this one section, with whether they're required or not by certain other properties stated in the description.

* `display_name` (type: `String`) - Required. The string used as the button's display text and node identifier. 
* `connect_method` (type: `String`, default: `"_on_save_option_button_pressed"`) - The string for the function name that the receiving node's script must have to handle the press of the button.
* `enable_on_save` (type: `bool`, default: `false`) - Bool used to decide whether the button should be disabled if the save slot is empty.
* `popup_path` (type: `String`, default: `null`) - The path to the scene file loaded and used as the recipient of `connect_method`. If left blank or empty (`""`), this will instead defer calls to other nodes, depending on how `popup_override` is setup. 
* `popup_override` (type: `String`, default: `null`) - String to determine where the `connect_method` is sent if `popup_path` is not provided. Only two properties are provided by default: `"POPUP_ROOT"` and `"SAVE_BUTTON"`. `SAVE_BUTTON` will direct the call to the save button directly, good if you've modified the `SaveSlotButton.gd` script and have locked in that modification, and `POPUP_ROOT` defers the call to the button container popup, which is mostly used for library internal functionality unless you extend it with your own mod.
* `send_additional_info` (type: `bool`, default: `false`) - whether the `connect_method` will receive two additional variables, being one for the save slot filepath, and the second for the specific save button. Make sure your method has both properties embedded within the function for it to work properly (e.g. `func _on_save_option_button_pressed(save_slot, save_button)`). If false, the method will just be called without any additional data.

#### Examples
This example comes directly from this library (with one of the buttons being uncommented for this document, but note comments have been left in). It has both a normal button, and one used by the library. 

The first button is the delete save button that is provided by the library to keep the same functionality usually provided by the button the save options button overrides, while the second is an example button that utilizes `send_additional_info` to display the information it returns. The example popup provided does exist within the library for you to check out.

```
const SAVE_BUTTONS = [
	{
		"display_name":"CONFIRM_OVERRIDE_GAME",
		"popup_path":null,
		"popup_override":"POPUP_ROOT", # "POPUP_ROOT" for menu root node, "SAVE_BUTTON" for obv save button
		"connect_method":"_on_DELETE_SAVE_pressed",
		"enable_on_save":true,
	},
	{
		"display_name":"TEST",
		"popup_path":"res://HevLib/scenes/better_title_screen/example/example.tscn",
		"connect_method":"_pressed",
		"enable_on_save":true,
		"send_additional_info":true
	},
]
```
