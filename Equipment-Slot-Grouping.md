This page covers all slot tags provided by this mod. Do note that you do not need to follow these tags, however, do note that they are case-sensitive, so please double check these if an equipment item isn't showing up where it should.

Tags are split into two types: equipment and slot, with each being further split into several categories based on what they represent, with most being required to be added to sort.

# Hardpoint Tagging
Hardpoint type tags - Used to specify the type of hardpoint. These are only used to apply a set of equipment tags assigned to each. Raw tag:`hardpoint_types`
* HARDPOINT_LOW_STRESS - Equipment:
  * EQUIPMENT_MASS_DRIVERS
  * EQUIPMENT_TURRETS
  * EQUIPMENT_NANODRONES
  * EQUIPMENT_IRON_THROWERS
  * EQUIPMENT_MINING_LASERS
  * EQUIPMENT_MICROWAVES
  * EQUIPMENT_SYNCHROTRONS
  * EQUIPMENT_CARGO_CONTAINER
  * EQUIPMENT_MINING_COMPANION
  * EQUIPMENT_IMPACT_ABSORBER
  * EQUIPMENT_BEACON
* HARDPOINT_HIGH_STRESS - Equipment:
  * EQUIPMENT_MASS_DRIVERS
  * EQUIPMENT_PLASMA_THROWERS
  * EQUIPMENT_PLASMA_THROWERS_HEAVY
  * EQUIPMENT_MANIPULATION_ARMS
  * EQUIPMENT_TURRETS
  * EQUIPMENT_NANODRONES
  * EQUIPMENT_IRON_THROWERS
  * EQUIPMENT_MINING_LASERS
  * EQUIPMENT_MICROWAVES
* HARDPOINT_SPINAL - Equipment:
  * EQUIPMENT_MASS_DRIVERS
  * EQUIPMENT_PLASMA_THROWERS
  * EQUIPMENT_TURRETS
  * EQUIPMENT_NANODRONES
  * EQUIPMENT_IRON_THROWERS
  * EQUIPMENT_MINING_LASERS
  * EQUIPMENT_MICROWAVES
* HARDPOINT_DOCKING_BAY - Equipment:
  * EQUIPMENT_NANODRONES
  * EQUIPMENT_TURRETS
  * EQUIPMENT_MINING_COMPANION
  * EQUIPMENT_CARGO_CONTAINER
* HARDPOINT_DRONE_POINT - Equipment:
  * EQUIPMENT_NANODRONES

Alignment tags - these tags let you determine if an equipment requires a specific alignment. If this is left blank, any aligned hardpoint will work. Raw tag: `alignments`
* ALIGNMENT_LEFT
* ALIGNMENT_RIGHT
* ALIGNMENT_CENTER

Equipment type tags - these tags represent the equipment types that can be fitted to a hardpoint. Raw tag: `equipment_types`
* EQUIPMENT_CARGO_CONTAINER
* EQUIPMENT_MINING_COMPANION
* EQUIPMENT_IMPACT_ABSORBER
* EQUIPMENT_BEACON
* EQUIPMENT_PLASMA_THROWERS
* EQUIPMENT_PLASMA_THROWERS_HEAVY
* EQUIPMENT_MANIPULATION_ARMS
* EQUIPMENT_MASS_DRIVERS
* EQUIPMENT_TURRETS
* EQUIPMENT_NANODRONES
* EQUIPMENT_IRON_THROWERS
* EQUIPMENT_MINING_LASERS
* EQUIPMENT_MICROWAVES
* EQUIPMENT_SYNCHROTRONS

System tags - a unique tag side, these tags are used purely in the adding and processing of a slot. It stores the desired system identifier of the slot, and is generally desired to be added as well. Normally it copies from the system identifier of the slot, however it's very recommended to be added as well to act as a default

The hardpoint type tag defaults can have tags added to or removed from them for a specific slot. These are done through the `equipment_overrides` tag, which is a dictionary split between two arrays of an `additives` tag and a `subtractives` tag, with self-explanatory names. Each array will contain strings of the equipment tags that would want to be added to or removed from a slot's capabilities.

An example script for adding slots is as follows. These examples are taken from how they're assigned via this mod.
```
extends Node

# Variable that is fetched by this library to add slots to.
var SLOT_TAGS = {}

# Working when the script is ready
func _ready():
	SLOT_TAGS = new_slot_tags

# Variable used for the new tags
# This can be done anywhere, just is done here to be made easiest
var new_slot_tags = {
	"RightRearSlot":{"slot_type":"HARDPOINT","hardpoint_type":"HARDPOINT_LOW_STRESS","hardpoint_alignment":"ALIGNMENT_RIGHT","equipment_overrides":{"subtractives":["EQUIPMENT_MASS_DRIVERS","EQUIPMENT_IRON_THROWERS","EQUIPMENT_MINING_LASERS","EQUIPMENT_MICROWAVES","EQUIPMENT_SYNCHROTRONS","EQUIPMENT_BEACON"]},"system_slot":"weaponSlot.rightBack.type"},
	"LeftBay1":{"slot_type":"HARDPOINT","hardpoint_type":"HARDPOINT_DOCKING_BAY","hardpoint_alignment":"ALIGNMENT_LEFT","equipment_overrides":{"additives":["EQUIPMENT_BEACON"]},"system_slot":"weaponSlot.leftBay1.type"},
	"LeftHighStress":{"slot_type":"HARDPOINT","hardpoint_type":"HARDPOINT_HIGH_STRESS","hardpoint_alignment":"ALIGNMENT_LEFT"},"system_slot":"weaponSlot.mainLeft.type"
}
```

Slot tags themselves can be added to, and used by your mod or another's mod, and can be done in your mod main as follows
```
extends Node

# Variable used by this library to add new tags
var EQUIPMENT_TAGS = {}




# Variable used to hold the new tags
# This can be done anywhere, just is done like this for convenience
var new_equipment_tags = {
	# Generic tag type system used for determining the slot behaviour (e.g. HARDPOINT, CARGO_BAY, NANODRONE_STORAGE, etc.)
	"slot_types":[
		"CARGO_BAY_ACCESSORIES"
	],
	# Tags used to determine what the equipment is (e.g. EQUIPMENT_CARGO_CONTAINER, EQUIPMENT_MASS_DRIVERS, EQUIPMENT_MICROWAVES, etc.)
	"equipment_types":[
		"EQUIPMENT_CARGO_HOLD_KIT"
	],
	# Tags used to determine an equipment's alignment (e.g. ALIGNMENT_RIGHT, ALIGNMENT_CENTER, etc.)
	"alignments":[
		"ALIGNMENT_BACK"
	],
	# Tag used to define a pre-set of `equipment_type` tags (e.g. HARDPOINT_LOW_STRESS, HARDPOINT_DOCKING_BAY, HARDPOINT_SPINAL)
	# Recommended to be used in conjunction with an `hardpoint_defaults` entry, as will otherwise be an empty array
	"hardpoint_types":[
		"HARDPOINT_TURRET"
	],
	# List of hardpoint types with equipment type tags to be assigned to them
	"hardpoint_defaults":{
		"HARDPOINT_TURRET":[
			"EQUIPMENT_TURRETS",
			"EQUIPMENT_NANODRONES"
		]
	}
}
```

# Equipment Tagging
Equipment tagging works on a similar basis, however holds significantly more limited data. It comprises of two strings that are assigned, one being an alignment tag if wanted to restrict it to a specific side of the ship, and if the alignment matches one in the list of assigned alignment tags, it will look for slots with only that alignment, otherwise any slot applicable with other tags will work. The other tag is named `tags`, being a misnomer from an old system of this library as it contains only one tag. If a slot passes the alignment check, and this tag is labeled under it's capabilities, it will be added.

The following is an example of how an equipment item is added in a mod's ModMain.
```
extends Node

# Variable searched for by this library for equipment to add
var ADD_EQUIPMENT_ITEMS = []

# Two variables that represent each equipment item being added.
# They're being written here to make it easier to read, this can be done anywhere
var cradle_left = {
	"system":"SYSTEM_CRADLE-L",
	"nameOverride":"SYSTEM_CRADLE",
	"price":50000,
	"slot_groups":{"alignment":"ALIGNMENT_LEFT","tags":"EQUIPMENT_CARGO_CONTAINER"}
}
var cradle_right = {
	"system":"SYSTEM_CRADLE-R",
	"nameOverride":"SYSTEM_CRADLE",
	"price":50000,
	"slot_groups":{"alignment":"ALIGNMENT_RIGHT","tags":"EQUIPMENT_CARGO_CONTAINER"}
}

# Working when the script is ready
func _ready():
	l("Readying")
	# Calls the addEquipmentItem function for each equipment variable
	addEquipmentItem(cradle_left)
	addEquipmentItem(cradle_right)
	l("Ready")

# Helper function that does a lot of the heavy lifting with adding slots to the variant
func addEquipmentItem(item_data: Dictionary):
	var Equipment = preload("res://HevLib/pointers/Equipment.gd")
	var equipment = Equipment.__make_equipment(item_data)
	ADD_EQUIPMENT_ITEMS.append(equipment)
```
