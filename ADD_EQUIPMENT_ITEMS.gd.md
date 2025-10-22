This file stores information about equipment desired to be added. It is almost equivalent in potential to directly modifying a `SystemShipUpgradeUI.tscn` instance, however they use snake case rather than camel case, and with the added restriction that it can only use properties existing in the vanilla scene or provided by the library (however, if you feel there is functionality that could be beneficial to add, write up an issue for it and I'll give it a look). 

Data for the equipment items is stored in constants to make data retrieval efficient and quick (e.g. `const EXAMPLE_EQUIPMENT = {}`, `const TEST_EQUIPMENT = {}`). The names of the constants do not matter. Do note that if any constant isn't formatted properly, it may cause severe issues.


* Required values:
These are the bare minimum properties that have to be set to allow for equipment to be added.
	* `system` (type: `String`) - This is the identification string used to ensure that the equipment can be referenced properly. This is also used for naming conventions if those are not explicitly set
	* `equipment_type` (type: `String`) - This determines the type of equipment. This is used later in the slot addition process to allow the same slot type to permit different equipment if desired. Equipment types added by the library can be found in a later section, however a mod can add additional equipment types in post.
	* `slot_type` (type: `String`) - This determines the type of slot that the equipment can appear in. Slot types added by the library can be found in a later section, however a mod can add additional slot types in post.

* Optional values:
These are properties that add more information to the equipment, a majority already available from `SystemShipUpgradeUI.tscn`
	* `num_val` (type: `int`, default: `-1`) - This is used if the slot is stored purely as a number and does not have a physical presence onboard the vessel (in vanilla, this is used by propellant storage, ammunition magazine, nanodrone components, turbine, ultracapacitor and reactor core.)
	* `capability_lock` (type: `bool`, default: `false`) - This is used to determine if the equipment should display if there is an equivalent available in the ship's scene. (in vanilla, this is used only by MPUs to make sure that the node exists on the ship)
	* `name_override` (type: `String`, default: `""`) - This is used to display a custom translation string if needed (typically if a system name has an extention, for instance a left item with a `-L` suffix, you'd want to use the base equipment name instead of making a translation string for all variants). If left blank ("") or omitted, defaults to the `system` value
	* `description` (type: `String`, default: `""`) - This option is used to display the description text. If left blank ("") or omitted, defaults to using the `system` name or `name_override` with `_DESC` appended on the end.
	* `manual` (type: `String`, default: `""`) - This option is used to display the equipment's manual text. If left blank ("") or omitted, defaults to using the `system` name or `name_override` with `_MANUAL` appended on the end.
	* `specs` (type: `String`, default: `""`) - This option is used to display the equipment specs. If left blank ("") or omitted, defaults to using the `system` name or `name_override` with `_SPECS` appended on the end.
	* `price` (type: `int`, default: `0`) - The purchase price of the equipment. This may or may not affect sell price, depends on the equipment and setup of the equipment and other driver modules.
	* `test_protocol` (type: `String`, default: `fire`) - The type of simulation used in the preview. Can be `lidar`, `fire`, `takeoff`, `bootup`, `cargo`, `remotecargo`, `hud`, `autopilot`, `detach`, `drone`, `arm`, `pdt`, `damage`. If using a blank or invalid protocol name, the ship will be stationary with the ship parameters shown.
	* `default` (type: `bool`, default: `false`) - Whether the equipment is the default selected for the slot.
	* `control` (type: `String`, default: `""`) - The control(s) that are displayed for use with the equipment. Must be equivalent to something set in the InputMap action list. (e.g. setting this to `ship_weapon_fire` shows the fire key)
	* `story_flag` (type: `String`, default: `""`) - If a story flag value needs to be met for the equipment to show. (e.g. the NDPT uses the flag `hardware.nakamura`). Must be set for the min and max values to work
	* `story_flag_min` (type: `int`, default: `-1`) - The value that the story flag must be greater than or equal to for the equipment to show. If set to -1, there is no minimum value.
	* `story_flag_max` (type: `int`, default: `-1`) - The value that the story flag must be less than or equal to for the equipment to show. If set to -1, there is no maximum value.
	* `warn_if_thermal_below` (type: `float`, default: `0.0`) - The minimum reactor power (in GW) where the thermal warning won't display. If multiple of the same equipment are installed for the same slot (for instance, with thrusters), it'll check that at least 50% of the number installed pass.
	* `warn_if_electric_below` (type: `float`, default: `0.0`) - The minimum electrical power (in MW) where the electrical warning won't display. If multiple of the same equipment are installed for the same slot (for instance, with thrusters), it'll check that at least 50% of the number installed pass.
	* `sticker_price_format` (type: `String`, default: `"%s E$"`) - The purchase price label format for single items. MUST contain one `%s` in the string to display the price.
	* `sticker_price_multi_format` (type: `String`, default: `"%s E$ (x%d)"`) - The purchase price label format for multiple items. MUST contain `%s` in the string to display the price, and one `%d` to display the equipment count.
	* `installed_color` (type: `Color`, default: `Color(0.0, 1.0, 0.0, 1.0)`) - The Color value in ARGB that the equipment will display when installed.
	* `disabled_color` (type: `Color`, default: `Color(0.2, 0.2, 0.2, 1.0)`) - The Color value in ARGB that the equipment will display when it cannot be purchased.
	* `alignment` (type: `String`, default: `""`) - The alignment of the equipment. This only applies when using the `HARDPOINT` slot type. Supported alignments by default are `ALIGNMENT_LEFT`, `ALIGNMENT_RIGHT`, `ALIGNMENT_CENTER`, however any alignment can be used if registered properly. If the alignment isn't valid or left blank, or the slot does not have an alignment, the equipment will work on any alignment. 
	* `restriction` (type: `String`, default: `""`) - A string used to limit equipment to a slot. If the slot uses a restriction, the equipment must have either a case-sensitive match, or no restriction string at all, to be added to the slot.
	* `config` (type: `Dictionary`, default: `{"id":null,"section":null,"entry":null}`) - A dictionary used to determine whether the equipment should be allowed to be added to slots. Must have an `id` (identifier of the config, the mod's manifest name for manifest configs), `section` (the config file section), and `entry` (the entry where the data is stored). All 3 must be present and as string types, and the resulting config must be stored as a boolean, for the check to happen. If the config entry is valid, that determines whether it'll be added, otherwise is added by default.

* Shorthands
These are shorthand methods to invoke sub modules during the process of adding equipment to slots. These are used to make it quicker to write the operations, however if the full module is still needed to be invoked, it's still more effective to write all calls to the module in the space. The only differences are that shorthands always set the `repairReplacementPrice` property to the `price` value, and the `systemName` property to the `system` value, both to keep consistency between equipment in the menu and what is installed to the ship.
	* `weapon_slot` (type: `Dictionary`) - A shorthand to invoke the WeaponSlotDriver module. The input dictionary is equivalent to it. See the section on WeaponSlotDriver for more information. Applicable only for `HARDPOINT` slot types.
        * `auxiliary_power_unit` (type: `Dictionary`) - A shorthand to invoke the AuxPowerDriver module. The input dictionary is equivalent to it. See the section on AuxPowerDriver for more information. Applicable only for `AUX_POWER_SLOT` slot types.

#### Examples

These first three examples come from Industries of Enceladus. These are used to describe the basics to adding hardpoint slots, adding alignments, and the difference between hardpoints and non-hardpoints.

This first example is a basic microwave equipment added by the mod. It's comprised of very little, with the only property being set outside of a usual minimum for a hardpoint being the manual using the vanilla microwave generator's manual. Note the equipment type is of microwaves, so this will be added to any slot allowing microwaves.
```
const MWTIGHTBEAM = {
	"system":"SYSTEM_MWTIGHTBEAM",
	"manual":"SYSTEM_MWG_MANUAL",
	"price":165000,
	"slot_type":"HARDPOINT",
	"equipment_type":"EQUIPMENT_MICROWAVES"
}
```

This second example (a new PDMWG variant) uses a few more properties. The `name_override` property is set, which means that the display name uses `SYSTEM_MWTIGHTBEAM_PDT` rather than `SYSTEM_MWTIGHTBEAM_PDT-L`, the`test_protocol` property is set to use the preview for turrets, and the alignment is restricted to left-aligned hardpoints. Note the equipment type is of turrets, so this will be added to any slot allowing turrets.
```
const MWTIGHTBEAM_PDT_L = {
	"system":"SYSTEM_MWTIGHTBEAM_PDT-L",
	"name_override":"SYSTEM_MWTIGHTBEAM_PDT",
	"manual":"SYSTEM_PDMWG_MANUAL",
	"price":265000,
	"test_protocol":"pdt",
	"slot_type":"HARDPOINT",
	"alignment":"ALIGNMENT_LEFT",
	"equipment_type":"EQUIPMENT_TURRETS"
}
```

This third example is of a new equipment and type added by the mod. It uses similar formatting to equipment, however note the `restriction` property, limiting this to slots with the same restriction.
```
const HOLD_MODIFIER_AMORPH5 = {
	"system":"SYSTEM_CARGO_MOD_AMORPH5",
	"manual":"SYSTEM_CARGO_MOD_AMORPH_MANUAL",
	"price":275000,
	"test_protocol":"takeoff",
	"slot_type":"HOLD_MODIFIERS",
	"restriction":"HOLDMODIFIER_DIVIDED", 
	"equipment_type":"EQUIPMENT_HOLD_MODIFIER"
}
```

This fourth example comes from the mod Derelict Delights. It shows a few other properties, such as `story_flag` and `story_flag_min` setting a minimum story value for this equipment to show, and the `weapon_slot` shorthand handling the weaponslot driver data within this file.
```
const exsuper_l = {
	"system":"SYSTEM_EXSUPER-L",
	"name_override":"SYSTEM_EXSUPER",
	"price":1100000,
	"alignment":"ALIGNMENT_LEFT",
	"test_protocol":"detach",
	"story_flag":"dd.story.interplanetary",
	"story_flag_min":10,
	"equipment_type":"EQUIPMENT_CARGO_CONTAINER",
	"slot_type":"HARDPOINT",
	"weapon_slot":{
		"path":"res://DerelictDelights/ships/modules/StorageContainerDockSuper-L.tscn",
		"data":[
			{
				"property":"position",
				"value":"Vector2( 0, 196 )"
			},
			{
				"property":"flip",
				"value":"true"
			}
		]
	}
}
```