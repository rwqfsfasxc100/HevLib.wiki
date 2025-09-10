This file contains a singular array constant with the desired order of slots. They will still be positioned nearby other slots with the same `system_slot` prefix, however this orders them at the bottom in the order they appear in the list. If not stated here, and multiple slots added are grouped together, they will be arbritrarily sorted due to the inability to get data in a consistently sequential order.

The constant it is stored in always has the same name `const SLOT_ORDER = []`

An example for it from the mod Industries of Enceladus:
```
const SLOT_ORDER = [
	"CargoAccessories",
	"HoldModifiersDivided",
	"HoldModifiersAmorphic",
	"CrewModifiers",
	"LeftTurretSlot",
	"RightTurretSlot",
	"RCSLarge",
	"TorchLarge"
]
```