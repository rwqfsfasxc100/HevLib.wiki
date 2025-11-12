# EquipmentDriver & Child Modules

EquipmentDriver is a module built into HevLib that allows for equipment and slots to be easily added into the Equipment menu without tediously modifying the `Upgrades.tscn` & related files as most mods would have done previously. All files related to this module are stored in a folder named `HEVLIB_EQUIPMENT_DRIVER_TAGS`. This has to be a second-generation folder, i.e. `res://<Mod Folder>/HEVLIB_EQUIPMENT_DRIVER_TAGS/`. If the folder is a first generation, or third generation or beyond, it will not register.

This module also helps keep compatibility with mods, due to all equipment added by mods being handled in one go, it forfeits the need to make sure that previous modifications are done properly.

## EquipmentDriver

EquipmentDriver is the main program of this module. It handles all interactions with the `Upgrades.tscn` file, and is required for adding any equipment via this module.

### [ADD_EQUIPMENT_ITEMS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/ADD_EQUIPMENT_ITEMS.gd)

This file stores information about equipment desired to be added. It is almost equivalent in potential to directly modifying a `SystemShipUpgradeUI.tscn` instance, however they use snake case rather than camel case, and with the added restriction that it can only use properties existing in the vanilla scene or provided by the library (however, if you feel there is functionality that could be beneficial to add, write up an issue for it and I'll give it a look). Data for the equipment items is stored in constants to make data retrieval efficient and quick, and the names of the constants do not matter. Do note that if any constant isn't formatted properly, it may cause severe issues.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/ADD_EQUIPMENT_ITEMS.gd)

### [ADD_EQUIPMENT_SLOTS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/ADD_EQUIPMENT_SLOTS.gd)

This file stores information about slots to be added. This module has a few extra built-in parameters that the driver uses than the equipment addition process.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/ADD_EQUIPMENT_SLOTS.gd)

### [EQUIPMENT_TAGS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/EQUIPMENT_TAGS.gd)

This file defines several of the properties used by equipment and slots. It lets you add to the list of `slot_types`, `equipment_types`, `alignments`, `hardpoint_types`, `slot_defaults`. Do note that if the tag exists already, it will be skipped even if it would have changed something.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/EQUIPMENT_TAGS.gd)

### [SLOT_ORDER.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/SLOT_ORDER.gd)

This file contains a singular array constant with the desired order of slots. They will still be positioned nearby other slots with the same `system_slot` prefix, however this orders them at the bottom in the order they appear in the list. If not stated here, and multiple slots added are grouped together, they will be arbritrarily sorted due to the inability to get data in a consistently sequential order.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/SLOT_ORDER.gd)

### [SLOT_TAGS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/SLOT_TAGS.gd)

Slot tags work with a similar format to the `ADD_EQUIPMENT_SLOTS.gd` system, however everything is contained in a single dictionary. It's used to modify the tags of a slot through the slot defaults tagging system, however it currently only works to modify existing defaults, and by which can only modify them through the `override_additive` and `override_subtractive` tags.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/SLOT_TAGS.gd)

## WeaponSlotDriver

WeaponSlotDriver is a submodule used to handle any interactions with WeaponSlot nodes, which means hardpoint-based equipment. It makes the process of adding to or modifying child nodes of the WeaponSlot nodes in ships. 

These modules work in a hierarchical fashion, where one level will make changes to the previous on a smaller level to produce the desired result. The current order is as follows:
1. `WEAPONSLOT_ADD.gd` Adding of equipment nodes and global modifications
2. `WEAPONSLOT_MODIFY_TEMPLATES.gd` Adding of equipment to template groups and modifying them globally
3. `WEAPONSLOT_MODIFY.gd` Modification of equipment globally after grouping
4. `WEAPONSLOT_SHIP_TEMPLATES.gd` Modification of equipment groups on a per-ship basis
5. `WEAPONSLOT_SHIP_MODIFY.gd` Modification of equipment individually on a per-ship basis 

## AuxPowerDriver

AuxPowerDriver is a submodule used to add aux units to the ship. It currently allows you to make new units based off of the vanilla MPDG and SMES unit templates. No custom units are planned, however if there's enough demand it will be a possibility.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/AUX_POWER_SLOT.gd)

## ShipModificationDriver

ShipModificationDriver is a submodule used to modify or add parts to the ship scene when being loaded. It aims to provide a more streamlined method to adding nodes to a ship without the need to instance the entire scene, as well as making for a uniform approach to modifying the processed storage amount, processed hold type, mass driver magazine, nanodrone component storage, propellant tank, ship mass, as well as crew space and morale.

### [MODIFY_INTERNALS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/MODIFY_INTERNALS.gd)

This file is used to make modifications to internal stat values that do not have a physical presence usually. These are appended to the ship whenever any valid equipment is installed to the ship. Do note that it'll only count each equipment once.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/MODIFY_INTERNALS.gd)

### [NODE_DEFINITIONS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/NODE_DEFINITIONS.gd)

This file is used to initiate nodes to be added to vessels with `SHIP_NODE_REGISTER.gd`. This is where you define the filepath to the scene to add, the position data (if the node has/needs position data), finalizing default properties, and any ships that will refuse to accept the node. Nodes have to be added through here as well as the filepath being valid for it to be added to the ship.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/NODE_DEFINITIONS.gd)

### [SHIP_NODE_REGISTER.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/SHIP_NODE_REGISTER.gd)

This file is used to add nodes to a ship. It allows you to define which nodes a ship type will add by default, if a fallback ship is used and if a specific ship type should be used for it, as well as modifying the position data and properties of the node when being added to the ship. The nodes don't specifically need to be from the same mod, they just have to be present after the initialization stage to be permitted.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/SHIP_NODE_REGISTER.gd)

### [SHIP_NODE_MODIFY.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/SHIP_NODE_MODIFY.gd)

This file is used to modify nodes of a ship (including other nodes added via other drivers). It uses a similar syntax to previous drivers, however is stup in a manner that requires a different method of writing due to every property having to be modified individually.

[More information is on it's dedicated page](https://github.com/rwqfsfasxc100/HevLib/wiki/SHIP_NODE_MODIFY.gd)