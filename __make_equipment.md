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
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":"",
	"":""
}

# Function will be called on ready as an example. 
# Due to the nature of the function, other single-run function calls can work too
# i.e. _init():
func _ready():
	

# Helper function that formats and appends the data provided to the variant
func addEquipmentItem(item_data: Dictionary):
	var equipment = Equipment.__make_equipment(item_data)
	ADD_EQUIPMENT_ITEMS.append(equipment)