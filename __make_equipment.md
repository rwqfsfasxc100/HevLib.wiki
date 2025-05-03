## Syntax
`HevLib`.`__make_equipment(equipment_data: Dictionary)`

> [!IMPORTANT]
> This command must be run in the modmain.gd file, or have it's returned variant sent to the modmain, as it requires a variable in the mod main to have the resulting dictionary to be added to any equipment slots.

An example that can be added to a ModMain.gd file is as follows:
```
extends Node

# Required for the addEquipmentItem() function and for HevLib to verify the equipment
var ADD_EQUIPMENT_ITEMS = []

# Example equipment item data. This one has all possible values filled, however if you omit any of these, it will use the default instead
# In my own opinion, most people will only be using the tags for name, price, naming overrides, and slots, however you may use any for any special usage.
# This can be either formatted (tabbed) or compact (single line) JSON, as it will parse as a dictionary just fine regardless.
var equipment_item = {
	"numVal":-1, # The numerical value of an equipment. Used only in equipment that has a number attached to it. Currently used in consumables (mass driver ammo, propellant, etc), and stat-only equipment (turbines, reactor rods, etc.). Defaults to -1 for equipment that doesn't use it
	"system":"SYSTEM_TEST", # The equipment item's internal name. Defaults to ""
	"capabilityLock":false, # Whether the equipment should check to see if the ship it's looking to apply to has the equipment stored within it's data. If it doesn't, it doesn't show. Defaults to ""
	"nameOverride":"SYSTEM_TEST_NAME", # An override for the displayed name. If left blank will use `system`. Useful if the same equipment has multiple forms with different system names, such as equipment for different sides. Defaults to ""
	"description":"SYSTEM_TEST_DESC", # An override for the description text. Uses `system`_DESC otherwise. Defaults to ""
	"manual":"SYSTEM_TEST_MANUAL", # An override for the manual text. Uses `system`_MANUAL otherwise. Defaults to ""
	"specs":"SYSTEM_TEST_SPECS", # An override for the specs text. Uses `system`_SPECS otherwise. Defaults to ""
	"price":100000, # The price to purchase the equipment. Defaults to 0
	"testProtocol":"fire", # The testing and comparison display shown when selecting the equipment. Defaults to "fire"
	"default":false, # Whether the equipment is the default is selected. Best leaving false for any slot with an empty slot. Defaults to false
	"control":"", # The action key displayed to use the equipment, based on InputMap actions. Defaults to ""
	"storyFlag":"", # If you want to lock equipment behind a story flag, will select this one. Defaults to ""
	"storyFlagMin":-1, # The minimum value of the selected flag to have it appear. Set to -1 for any value. Defaults to -1
	"storyFlagMax":-1, # The maximum value of the selected flag to have it appear. Set to -1 for any value. Defaults to -1
	"warnIfThermalBelow":0.0, # The minimum reactor power recommended for the equipment. A reactor core that produces fewer GW of thermal than this will show the warning icon. Defaults to 0.0
	"warnIfElectricBelow":0, # The minimum turbine power recommended for the equipment. A turbine that produces fewer MW of electrical power than this will show the warning icon. Defaults to 0.0
	"stickerPriceFormat":"%s E$", # The price formatting standard. %s is the price value. Defaults to "%s E$"
	"stickerPriceMultiFormat":"%s E$ (x%d)", # The price formatting standard when more than one will be installed to the ship. %s is the price per item, and %d is the number of equipment. Defaults to "%s E$ (x%d)"
	"installedColor":Color(0.0, 1.0, 0.0, 1.0), # The colour of the icon when installed to the ship. Defaults to Color(0.0, 1.0, 0.0, 1.0)
	"disabledColor":Color(0.2, 0.2, 0.2, 1.0), # The colour of the icon when unable to be installed to the ship. Defaults to Color(0.2, 0.2, 0.2, 1.0)
	"slots":[], # The node names of the slots that will always have this item added to. These take preference and cannot be overwritten by tags. Defaults to []
	"slot_groups":{} # A dictionary containing tags that define behaviour to be placed into applicable equipment slots. The `slots` tag will always override these, however it requires knowledge of applicable slots. Check the grouping page (found at https://github.com/rwqfsfasxc100/HevLib/wiki/Equipment-Slot-Grouping) for more information on tags, or ask me in the discord for more help. Defaults to {}
}

# Function will be called on ready as an example. 
# Due to the nature of the function, other single-run function calls can work too
# i.e. _init():
func _ready():
	# Calls the addEquipmentItem function and provides it with the dictionary stated with the equipment_item variant. 
	addEquipmentItem(equipment_item)

# Instances the equipment pointer for use with the proper functions
var Equipment = preload("res://HevLib/pointers/Equipment.gd")

# Helper function that formats and appends the data provided to the variant
func addEquipmentItem(item_data: Dictionary):
	var equipment = Equipment.__make_equipment(item_data)
	ADD_EQUIPMENT_ITEMS.append(equipment)
```
Having addEquipmentItem do a lot of the work for you is a handy tool, but not required. The only necessary part is the ADD_EQUIPMENT_ITEMS variant being in the ModMain.gd file, and as an array of viable dictionaries, as this variant is what the library checks for.