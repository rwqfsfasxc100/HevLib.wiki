This file is used to define which nodes to add to a specific ship, as well as setting up parent-child relationships for new ships.

This file stores data in constants, each unique to a specific vessel (for example, `const SHIP_TRTL_OCP = {)`). It allows you to provide a handful of settings to handle ship setup, and the rest behaves similarly to [NODE_DEFINITIONS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/NODE_DEFINITIONS.gd)

* Required variables - data required to be stored in the constant to allow it to function
  * `ship_name` (type: `String`) - The name of the ship to work on. Must be exactly the same as the ship's `shipName` variable.

* Required variables for new ships - data required to setup new, non-variant ships (and some variant ships in some cases) - Note that these can only be set once, and will not take effect on ships that have already had this data set (e.g. vanilla ships, ships from other mods)
  * `fallback_override` (type: `String`, default: `ship.baseShipName`) - The ship node data to fall back to. By default it uses the `baseShipName` variable of the ship, but setting this will use a different `shipName` to search by. 
  * `fallback_to_base_ship` (type: `bool`, default: `true`) - Whether to load nodes not instanced from this constant from the variant base ship, equivalent to the ship's `baseShipName` variable if not defined with `fallback_override`. Set this to false if you don't want to get data from a base variant. If the ship is a base variant, it's also a good idea to disable this as it makes it more efficient to load due to it not doing the same thing twice.

* `node_definitions` (type: `Dictionary`, default: `{}`) - this is the variable used to define nodes to be added to a ship. It contains data in a very similar manner to `NODE_DEFINITIONS.gd`, with a few minor changes.

Each entry will be the constant name of an entry in `NODE_DEFINITIONS.gd`, and it will contain two entries within a sub-dictionary: `position_data` and `properties`. `position_data` handles the position, rotation and scale values in the same manner, while `properties` handles direct modification of variables of the node and sub-nodes (which can also include positional values if you want to further modify after other operations`)

#### Examples
These examples come from the Industries of Enceladus mod, and have been truncated down to show only necessary functionality.

This first example is used to modify the stock K37. Note the lack of `fallback_to_base_ship` or `fallback_override`, as these aren't needed due to being already set by the library as it's a vanilla ship. Also note that `IOE_BAY_AUX_PERSIST` is set with a blank dictionary as it doesn't have any properties to modify, but still needs to adhere to dictionary formatting.
```
const SHIP_TRTL = {
	"ship_name":"SHIP_TRTL",
	"node_definitions":{
		"IOE_PREPROC_0x30":{
			"position_data":{
				"position":[-32,-75],
				"scale":[0.8]
			},
			"properties":{
				"ProcessingArea/ZoneBottom/position":{
					"method":"center_to_ship",
					"ignore_scaling":true
				},
				"ProcessingArea/ZoneTop/position":{
					"method":"center_to_ship",
					"ignore_scaling":true
				},
				"ProcessingArea/ZoneBottom/polygon":{
					"method":"copy",
					"node_path":"CargoHoldArea/CollisionPolygon2D"
				},
				"ProcessingArea/ZoneTop/polygon":{
					"method":"copy",
					"node_path":"CargoHoldArea/CollisionPolygon2D"
				},
				"ProcessingArea/ZoneBottom/scale":{
					"method":"invert_scaling",
				},
				"ProcessingArea/ZoneTop/scale":{
					"method":"invert_scaling",
				},
			}
		},
		"IOE_BAY_AUX_PERSIST":{},
	},
}
```

This second example is related to the first. It still inherits the nodes from the K37, however `IOE_BAY_AUX_PERSIST` has to be defined due to it having the `recurse_to_variants` property having been set to false.
```
const SHIP_TRTL_LCB = {
	"ship_name":"SHIP_TRTL_LCB",
	"node_definitions":{
		"IOE_BAY_AUX_PERSIST":{},
	}
}
```