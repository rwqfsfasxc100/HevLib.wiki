This page covers all slot tags provided by this mod. Do note that you do not need to follow these tags, however, do note that they are case-sensitive, so please double check these if an equipment item isn't showing up where it should.

Tags are split into several categories based on what they represent, with most being required to be added to sort.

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

The hardpoint type tag defaults can have tags added to or removed from them for a specific slot. These are done through the `equipment_overrides` tag, which is a dictionary split between two arrays of an `additives` tag and a `subtractives` tag, with self-explanatory names. Each array will contain strings of the equipment tags that would want to be added to or removed from a slot's capabilities.

An example dictionary for adding slots is as follows. These examples are taken from how they're assigned via this mod.
```
{
	"RightRearSlot":{"slot_type":"HARDPOINT","hardpoint_type":"HARDPOINT_LOW_STRESS","hardpoint_alignment":"ALIGNMENT_RIGHT","equipment_overrides":{"subtractives":["EQUIPMENT_MASS_DRIVERS","EQUIPMENT_IRON_THROWERS","EQUIPMENT_MINING_LASERS","EQUIPMENT_MICROWAVES","EQUIPMENT_SYNCHROTRONS","EQUIPMENT_BEACON"]}},
	"LeftBay1":{"slot_type":"HARDPOINT","hardpoint_type":"HARDPOINT_DOCKING_BAY","hardpoint_alignment":"ALIGNMENT_LEFT","equipment_overrides":{"additives":["EQUIPMENT_BEACON"]}},
	"LeftHighStress":{"slot_type":"HARDPOINT","hardpoint_type":"HARDPOINT_HIGH_STRESS","hardpoint_alignment":"ALIGNMENT_LEFT"},
}
```

