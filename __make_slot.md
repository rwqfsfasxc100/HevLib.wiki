## Syntax
`HevLib`.`__make_slot(slot_data: Dictionary)`

> [!IMPORTANT]
> This command must be run in the modmain.gd file, or have it's returned variant sent to the modmain, as it requires a variable in the mod main to have the resulting dictionary to be added to any equipment slots.

An example that can be added to a ModMain.gd file is as follows:
```
extends Node

# Required for the addEquipmentSlot() function and for HevLib to verify the equipment slots
var ADD_EQUIPMENT_SLOTS = []

# Example equipment slot data. This one has all possible values filled, however if you omit any of these, it will use the default instead
# In my own opinion, most people will only be using the tags for , however you may use any for any special usage.
# This can be either formatted (tabbed) or compact (single line) JSON, as it will parse as a dictionary just fine regardless.
var equipment_slot = {
	"system_slot":"", # The slot identifier that an equipment node will use to differentiate. e.g. "weaponSlot.main.type". Defaults to ""
	"slot_node_name":"MISSING_SLOT_NAME", # The node name used for equipment to add to. Same data used for the slots array in __make_equipment. Defaults to "MISSING_SLOT_NAME"
	"slot_displayName":"SLOT_MISSING_DATA", # The translation string used for the slot in the equipment menu. Defaults to "SLOT_MISSING_DATA"
	"slot_groups":{}, # The group tags that the equipment will also check for in the slots not defined in slots. Check the grouping page (found at https://github.com/rwqfsfasxc100/HevLib/wiki/Equipment-Slot-Grouping) for more information on tags, or ask me in the discord for more help. Defaults to {}
	"has_none":true, # Whether the slot will have an empty or "none" equipment option. This is the generic none option seen on hardpoints, if you want a custom none object with specific text and manuals (e.g. cover for projectile magazine for mass driver ammo), you will need to make it yourself. Defaults to true
	"always_display":true, # Whether the slot will always display regardless of whether the ship has a node with the system_slot on it. Defaults to true
	"restrict_type":"", # Restricts the ship type to that of the reactor type. Vanilla currently accepts "fission" and "fusion". Leave blank for all ships to use it. Defaults to ""
	"open_by_default":false, # Whether the slot should be open when opening the equipment menu. Defaults to false
	"limit_ships":[], # If not blank, an array of ship names which this slot will only show on. Thanks to spaceDOTexe for this implementation in the original IoE. Defaults to []
	"invert_limit_logic":false # Whether to invert the ship limiting option. If true, any ship in the limit_ships array will not have this slot show up. Thanks again to spaceDOTexe for this implementation in the original IoE. Defaults to false
}

# Function will be called on ready as an example. 
# Due to the nature of the function, other single-run function calls can work too
# i.e. _init():
func _ready():
	# Calls the addEquipmentSlot function and provides it with the dictionary stated with the equipment_item variant. 
	addEquipmentSlot(equipment_slot)


# Instances the equipment pointer for use with the proper functions
var Equipment = preload("res://HevLib/pointers/Equipment.gd")

# Adds new equipment slots from an input dictionary
# Requires the ADD_EQUIPMENT_SLOTS variable to be set up
# Check the documentation JSON for usage
func addEquipmentSlot(slot_data: Dictionary):
	var slot = Equipment.__make_slot(slot_data)
	ADD_EQUIPMENT_SLOTS.append(slot)
```

Having addEquipmentSlot do a lot of the work for you is a handy tool, but not required. The only necessary part is the ADD_EQUIPMENT_SLOTS variant being in the ModMain.gd file, and as an array of viable dictionaries, as this variant is what the library checks for.