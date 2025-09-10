# EquipmentDriver & Child Modules

EquipmentDriver is a module built into HevLib that allows for equipment and slots to be easily added into the Equipment menu without tediously modifying the `Upgrades.tscn` & related files as most mods would have done previously. All files related to this module are stored in a folder named `HEVLIB_EQUIPMENT_DRIVER_TAGS`. This has to be a second-generation folder, i.e. `res://<Mod Folder>/HEVLIB_EQUIPMENT_DRIVER_TAGS/`. If the folder is a first generation, or third generation or beyond, it will not register.

This module also helps keep compatibility with mods, due to all equipment added by mods being handled in one go, it forfeits the need to make sure that previous modifications are done properly.

## EquipmentDriver

EquipmentDriver is the main program of this module. It handles all interactions with the `Upgrades.tscn` file, and is required for adding any equipment via this module.

### [ADD_EQUIPMENT_ITEMS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/ADD_EQUIPMENT_ITEMS.gd)

This file stores information about equipment desired to be added. It is almost equivalent in potential to directly modifying a `SystemShipUpgradeUI.tscn` instance, however they use snake case rather than camel case, and with the added restriction that it can only use properties existing in the vanilla scene or provided by the library (however, if you feel there is functionality that could be beneficial to add, write up an issue for it and I'll give it a look). Data for the equipment items is stored in constants to make data retrieval efficient and quick, and the names of the constants do not matter. Do note that if any constant isn't formatted properly, it may cause severe issues.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/ADD_EQUIPMENT_ITEMS.gd)

### ADD_EQUIPMENT_SLOTS.gd

This file stores information about slots to be added. This module has a few extra built-in parameters that the driver uses than the equipment addition process.

* Required values:
These are the values required to ensure that a slot gets added.
	* `system_slot` (type: `String`) - This is the slot type that gets translated onto the ship's configuration. Note: All hardpoint slots start with `weaponSlot`. (for example, `weaponSlot.main.type` is the vanilla slot for the high stress hardpoint, `aux.power` is the vanilla slot for AUX units, and `cargo.equipment` is the vanilla slot for baffles and MPUs)
	* `slot_node_name` (type: `String`) - This is the name given to the slot's node. This is useful for other EquipmentDriver operations, as using it to iterate through slots is considerably more efficient than other methods, and makes it easier to differentiate from very similar slots.

* Optional values
	* `slot_display_name` (type: `String`, default: `"SLOT_MISSING_DATA"`) - This is the name or translation string given to the slot. It does technically have a fallback, but it's highly recommended to provide one to make identification.
	* `slot_type` (type: `String`, default: `"HARDPOINT"`) - This is the slot type that directly affects what equipment is added. If omitted, defaults to "HARDPOINT", and requires the `hardpoint_type` property to be set instead. Can be either a type defined by this library or another mod. See a later section for slot types added by the library by default.
	* `hardpoint_type` (type: `String`, default: `""`) - This is the specification string when the slot type is `HARDPOINT`. Has no default, so has to be set to provide a default set of equipment and equipment has to be added via overrides. Information on this set of tags can be found at a later section.
	* `has_none` (type: `bool`, default: `true`) - Determines whether to add a basic "None" slot. This slot has no parameters, so will be the same whenever called. If you want to give it different descriptions or stats, please consider making your own none equipment in the Equipment addition process and set price to 0.
	* `always_display` (type: `bool`, default: `true`) - Determines whether the slot should appear by default, or require the slot to have corresponding nodes on the ship. If set to true, can be further restricted by later properties.
	* `restrict_type` (type: `String`, default: `""`) - Determines the required `shipType` variable in the selected ship's node. If blank or omitted on the equipment or ship, the type is ignored, otherwise the type must be an exact match. Vanilla shipTypes are `fission` for most ships, and `fusion-dec` for the Model E
	* `open_by_default` (type: `bool`, default: `false`) - Whether the slot should be opened up by default. Usually best being left false or omitted.
	* `limit_ships` (type: `PoolStringArray`, default: `[]`) - An array of strings that lists `shipName` variables to match. If the selected ship's `shipName` matches, the slot will appear, otherwise the slot won't show if it would have.
	* `invert_limit_logic` (type: `bool`, default: `false`) - If true, inverts the logic of `limit_ships`. Any match in that array now hides the slot from the equipment menu.
	* `alignment` (type: `bool`, default: `true`) - If a desired alignment for hardpoints (if the slot_type isn't HARDPOINT, doesn't have any effecy). If not blank or omitted, only hardpoint equipment with either no alignment or a matching alignment will show.
	* `restriction` (type: `String`, default: `""`) - Respective for the restriction tag with equipment. If set, only matching equipment with either no restriction or an equal match will show. 
	* `override_additive` (type: `PoolStringArray`, default: `[]`) - An array of equipment types that will be allowed onto the slot ontop of equipment in the slot_type/hardpoint_type default.
	* `override_subtractive` (type: `PoolStringArray`, default: `[]`) - An array of equipment types that will be removed from a slot. This is performed after override_additive, so will take priority. Allows for equipment to be removed from a slot's default or added by other mods in post.

#### Examples

These first three examples come from the mod Industries of Enceladus, and cover a majority of properties and their uses.

This first slot example is of a new hardpoint to hold turrets and nanodrones (note that the hardpoint type isn't a default type, and is added by the mod. This will be covered in an example made for that tagging system). It also does not display by default, and uses a left alignment.
```
const TURRET_LEFT = {
	"system_slot":"weaponSlot.turretLeft.type",
	"slot_node_name":"LeftTurretSlot",
	"slot_display_name":"SLOT_TURRET_LEFT",
	"always_display":false,
	"slot_type":"HARDPOINT",
	"hardpoint_type":"HARDPOINT_TURRET",
	"alignment":"ALIGNMENT_LEFT"
}
```

This second example adds a new slot type, equivalent to the hold modifier equipment example from the equipment addition process. Note that the restriction does not match that of said example, so that example equipment won't be added to this slot. This also has `add_vanilla_equipment` set to false. Vanilla equipment won't be added as it's not set to be added, however setting it to false for slots like these vastly speeds up the process of adding slots as it doesn't have to iterate through ~100+ equipment items.
```
const HOLD_MODIFIER_AMORPHIC = {
	"system_slot":"cargo.modifierAmorphic",
	"slot_node_name":"HoldModifiersAmorphic",
	"slot_display_name":"SLOT_CARGOBAY_MOD",
	"always_display":false,
	"add_vanilla_equipment":false,
	"slot_type":"HOLD_MODIFIERS", 
	"restriction":"HOLDMODIFIER_AMORPHIC"
}
```

This third example makes use of ship limiting. It behaves similarly to the last one, but instead of limiting equipment, it checks the ship name, and considering `invert_limit_logic` is set to true, if the ship matches the array, the slot will be hidden. 
```
const CARGO_ACCESSORIES = {
	"system_slot":"cargo.aux",
	"slot_node_name":"CargoAccessories",
	"slot_display_name":"SLOT_CARGO_AUX",
	"always_display":false,
	"add_vanilla_equipment":false,
	"slot_type":"CARGO_ACCESSORIES",
	"limit_ships":[
		"SHIP_PROSPECTOR_BALD",
		"SHIP_KITSUNE",
		"SHIP_TRTL_T",
		"SHIP_TRTL_R",
		"SHIP_EIME",
		"SHIP_YME",
		"SHIP_OCP209",
		"SHIP_OCP209_SNAP",
		"SHIP_OCP213_TWIN",
		"SHIP_OCP-SALVAGE",
		"SHIP_OBERON",
		"SHIP_ATLAS_WASP",
		"SHIP_CK65",
		"SHIP_CK69",
	],
	"invert_limit_logic":true
}
```










