This file stores information on any changes to internal storages (processed hold capacity, processed hold type, mass driver ammo magazine, nanodrone component storage, propellant tank, and general ship mass) as well as to crew handling (crew count and ship morale bonus). This is provided to make a change in storage post to equipment being installed more streamlined, as well to remove requirements that a node with proper programming must be installed to each ship desiring this functionality.

Data for this file is stored within a single array constant to make retrieval of this information uniform. This array stores dictionaries, each will be setup differently depending on how you desire the outcome with the equipment installed. The constant is setup as follows, with example empty dictionaries as to how the data is stored: `const MODIFY_INTERNALS = [{},{}]`.

* Required values: This contains a single value, however it's the only thing required to be in a dictionary for it's data to work properly.
  * `system` (type: `String`) - This is the identification string matched against the ship's config. If the system is installed somewhere in the configuration, it will take effect. It'll only take effect once, even if installed multiple times.
* Optional values: Theses are the options that actually modify the ship based on the systems installed.
  * `storage_flat` (type: `int`, default: `0`) - A flat rate that the processed storage hold is expanded by. If the hold is amorphic or mono, it expands by 6 times this amount to compensate. Adds after `storage_multi` operations.
  * `storage_ammo` (type: `int`, default: `0`) - The amount of mass driver ammo to change the maximum by.
  * `storage_nanodrones` (type: `float`, default: `0.0`) - The amount of nanodrone components to change the maximum by.
  * `storage_propellant` (type: `float`, default: `0.0`) - The amount of propellant to change the maximum by.
  * `storage_multi_upper` (type: `float`, default: `1.0`) - The numerator used to change the total hold size by a multiplicative factor. Equation uses `storage_multi_upper` / `storage_multi_lower`
  * `storage_multi_lower` (type: `float`, default: `1.0`) - The denominator used to change the total hold size by a multiplicative factor. Equation uses `storage_multi_upper` / `storage_multi_lower`
  * `force_type` (type: `String`, default: `""`) - If the processed hold type should be a specific type. Vanilla accepts `divided`, `mono` and `amorphic`. If changing from divided to mono or amorphic, the hold will expand to compensate. If left blank or omitted, the process is skipped which should save loading times on equipment that works for one type and does not change type.
  * `crew_count` (type: `int`, default: `0`) - The amount to change currently available crew. Installing equipment with this can cause a little jank however.
  * `crew_morale` (type: `float`, default: `0.0`) - How much to change the morale stability point on the ship. Limits itself between -0.5 and 0.5, if the ship's morale stability point ends up above or below that will be clamped to either maximum or minimum.
  * `mass` (type: `float`, default: `0.0`) - How much to change the ship's mass by. Is a little jank and doesn't display properly on HUDs as of now.
  * `mass_per_crew` (type: `float`, default: `0.0`) - increases the mass of the equipment for every crew slot that the ship can fit. This dynamically changes when modifying crew numbers
  * `mass_per_processed_tonne` (type: `float`, default: `0.0`) - adds mass based on how much processed capacity the ship has, at a ratio of `x` kg per tonne of processed storage capacity. Will take into account amorphic holds, and multiply by 6 accordingly
  * `mass_per_tonne_total_storage_added` (type: `float`, default: `0.0`) - adds mass based on how much storage is added by the equipment, based on the values of `storage_flat`, `storage_ammo`, `storage_nanodrones`, `storage_propellant`, `storage_multi_upper`, and `storage_multi_lower` at a ratio of `x` kg per tonne of storage added. This also works conversely, where any decrease in storage will also decrease mass.

#### Examples
These examples come from the Industries of Enceladus mod, and should display a majority of uses with the provided options.

In order:
* SYSTEM_CARGO_AUX_BIGFAB: Adding 5 tonnes of storage for both nanodrones and ammo
* SYSTEM_CARGO_MOD_2K: Adding 2 tonnes of processed storage per mineral (12 tonnes if on an amorphic/mono ship) and increasing ship mass by 1 tonne
* SYSTEM_CARGO_MOD_BOLTS: Keeping hold size the same, but converting hold to divided.
* SYSTEM_CARGO_MOD_AMORPH4: Changing the base hold size to half of what it usually is, and converting the hold type to amorphic
* SYSTEM_CREW_ADD_BUNK: Adding one extra crew slot, and reducing the stability point to a -60% happiness level
* SYSTEM_CREW_ADD_BUNK2: Adding two extra crew slots, and reducing the stability point to a -80% happiness level
```
const MODIFY_INTERNALS = [
	{
		"system":"SYSTEM_CARGO_AUX_BIGFAB",
		"storage_ammo":5000,
		"storage_nanodrones":5000
	},
	{
		"system":"SYSTEM_CARGO_MOD_2K",
		"storage_flat":2000,
		"mass":1000
	},
	{
		"system":"SYSTEM_CARGO_MOD_BOLTS",
		"storage_multi":1/1,
		"force_type":"divided",
		"mass":-650
	},
	{
		"system":"SYSTEM_CARGO_MOD_AMORPH4",
		"storage_multi_upper":1,
		"storage_multi_lower":2,
		"force_type":"amorphic",
		"mass":1500
	},
	{
		"system":"SYSTEM_CREW_ADD_BUNK",
		"crew_count":1,
		"crew_morale":-0.3
	},
	{
		"system":"SYSTEM_CREW_ADD_BUNK2",
		"crew_count":2,
		"crew_morale":-0.4
	}
]
```