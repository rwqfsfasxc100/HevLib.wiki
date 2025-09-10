This file defines several of the properties used by equipment and slots. It lets you add to the list of `slot_types`, `equipment_types`, `alignments`, `hardpoint_types`, `slot_defaults`. Do note that if the tag exists already, it will be skipped even if it would have changed something.

This data is kept within a singular dictionary, stated with `const EQUIPMENT_TAGS = {}`. Each tag addition is set with the tag type as the key.

### slot_types

This tag is an array containing strings of new slot types. 

```
"slot_types":[
	"HOLD_MODIFIERS",
	"CARGO_ACCESSORIES",
	"CREW_MODIFIERS",
	"LARGE_TORCH",
	"LARGE_RCS"
]
```

### equipment_types

This tag is an array containing strings of new equipment types. 

```
"equipment_types":[
	"EQUIPMENT_MANIPULATOR_LIGHT",
	"EQUIPMENT_HOLD_MODIFIER",
	"CARGO_ACCESSORIES",
	"CREW_MODIFIER",
	"THRUSTER_LARGE_MAIN_ENGINE"
]
```

### alignments

This tag is an array containing strings of new alignments. 

```
"alignments":[
	"ALIGNMENT_REAR"
]
```

### hardpoint_types

This tag is an array containing strings of new equipment types. 

```
"hardpoint_types":[
	"HARDPOINT_TURRET"
]
```

### slot_defaults

This tag is different from the rest, instead being a dictionary where each key is a `slot_type` or `hardpoint_type` variable, containing an array of strings for equipment allowed on the slot/hardpoint by default.

```
"slot_defaults":{
	"HARDPOINT_LOW_STRESS":[
		"EQUIPMENT_MANIPULATOR_LIGHT"
	],
	"HARDPOINT_HIGH_STRESS":[
		"EQUIPMENT_MANIPULATOR_LIGHT"
	],
	"HARDPOINT_SPINAL":[
		"EQUIPMENT_MANIPULATOR_LIGHT"
	],
	"HARDPOINT_TURRET":[
		"EQUIPMENT_TURRETS",
		"EQUIPMENT_NANODRONES"
	],
	"HOLD_MODIFIERS":[
		"EQUIPMENT_HOLD_MODIFIER"
	],
	"CARGO_ACCESSORIES":[
		"CARGO_ACCESSORIES"
	],
	"CREW_MODIFIERS":[
		"CREW_MODIFIER"
	],
	"LARGE_TORCH":[
		"THRUSTER_LARGE_MAIN_ENGINE"
	],
}
```



A full example from the mod Industries of Enceladus will concatenate the examples to show how each tag can be added to the dictionary:
```
const EQUIPMENT_TAGS = {
	"slot_types":[
		"HOLD_MODIFIERS",
		"CARGO_ACCESSORIES",
		"CREW_MODIFIERS",
		"LARGE_TORCH",
		"LARGE_RCS"
	],
	"equipment_types":[
		"EQUIPMENT_MANIPULATOR_LIGHT",
		"EQUIPMENT_HOLD_MODIFIER",
		"CARGO_ACCESSORIES",
		"CREW_MODIFIER",
		"THRUSTER_LARGE_MAIN_ENGINE"
	],
	"alignments":[
		"ALIGNMENT_REAR"
	],
	"hardpoint_types":[
		"HARDPOINT_TURRET"
	],
	"slot_defaults":{
		"HARDPOINT_LOW_STRESS":[
			"EQUIPMENT_MANIPULATOR_LIGHT"
		],
		"HARDPOINT_HIGH_STRESS":[
			"EQUIPMENT_MANIPULATOR_LIGHT"
		],
		"HARDPOINT_SPINAL":[
			"EQUIPMENT_MANIPULATOR_LIGHT"
		],
		"HARDPOINT_TURRET":[
			"EQUIPMENT_TURRETS",
			"EQUIPMENT_NANODRONES"
		],
		"HOLD_MODIFIERS":[
			"EQUIPMENT_HOLD_MODIFIER"
		],
		"CARGO_ACCESSORIES":[
			"CARGO_ACCESSORIES"
		],
		"CREW_MODIFIERS":[
			"CREW_MODIFIER"
		],
		"LARGE_TORCH":[
			"THRUSTER_LARGE_MAIN_ENGINE"
		],
	}
}
```