Slot tags work with a similar format to the `ADD_EQUIPMENT_SLOTS.gd` system, however everything is contained in a single dictionary. It's used to modify the tags of a slot through the slot defaults tagging system, however it currently only works to modify existing defaults, and by which can only modify them through the `override_additive`, `override_subtractive`, `limit_ships` and `prevent_ships` tags. Each slot entry will use the slot node name, rather than slot type.

The `override_additive` and `override_subtractive` tags are formatted like usual, being a PoolStringArray containing equipment types. These operate after the other equipment tagging systems have sorted, but before equipment has been added to slots. The `limit_ships` and `prevent_ships` tags operate like usual, being a PoolStringArray of `shipName`s for every ship for the slot to be desired to be placed on or removed from. Everything is done through the single `SLOT_TAGS` constant, and formatted as `const SLOT_TAGS = {}`

An example is as follows:
```
const SLOT_TAGS = {
	"MiddleRightWeaponSlot":{"override_subtractive":["EQUIPMENT_BEACON","EQUIPMENT_CARGO_CONTAINER","EQUIPMENT_MINING_COMPANION","EQUIPMENT_IMPACT_ABSORBER"]},
	"LeftBay1":{"override_additive":["EQUIPMENT_BEACON"]},
	"Thrusters":{"prevent_ships":["SHIP_TSUKUYOMI_IOT"]},
}
```