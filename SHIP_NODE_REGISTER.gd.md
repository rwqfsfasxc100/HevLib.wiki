This file is used to define which nodes to add to a specific ship, as well as setting up parent-child relationships for new ships.

This file stores data in constants, each unique to a specific vessel (for example, `const SHIP_TRTL_OCP = {)`). It allows you to provide a handful of settings to handle ship setup, and the rest behaves similarly to [NODE_DEFINITIONS.gd](https://github.com/rwqfsfasxc100/HevLib/wiki/NODE_DEFINITIONS.gd)

* Required variables - data required to be stored in the constant to allow it to function
  * `ship_name` (type: `String`) - The name of the ship to work on. Must be exactly the same as the ship's `shipName` variable.

* Required variables for new ships - data required to setup new, non-variant ships (and some variant ships in some cases) - Note that these can only be set once, and will not take effect on ships that have already had this data set (e.g. vanilla ships, ships from other mods)
  * `fallback_override` (type: `String`, default: `ship.baseShipName`) - The ship node data to fall back to. By default it uses the `baseShipName` variable of the ship, but setting this will use a different `shipName` to search by. 
  * `fallback_to_base_ship` (type: `bool`, default: `true`) - Whether to load nodes not instanced from this constant from the variant base ship, equivalent to the ship's `baseShipName` variable if not defined with `fallback_override`. Set this to false if you don't want to get data from a base variant. If the ship is a base variant, it's also a good idea to disable this as it makes it more efficient to load due to it not doing the same thing twice.

* `node_definitions` (type: `Dictionary`, default: `{}`) - this is the variable used to define nodes to be added to a ship. It contains data in a very similar manner to `NODE_DEFINITIONS.gd`, with a few minor changes.

Each entry will be the constant name of an entry in `NODE_DEFINITIONS.gd`, and it will contain two entries within a sub-dictionary: `position_data` and `properties`. `position_data` handles the position, rotation and scale values in the same manner, while `properties` handles direct modification of variables of the node and sub-nodes (which can also include positional values if you want to further modify after other operations`). An additional property `parent_node_path` can be used to set the node path to the node which the added node will be a child of, however if not provided or the path is invalid, it'll instead resort to the standard behaviour of adding to the root ship node.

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

This third example is used to show the use of `parent_node_path`, where MPUs are being added to the right beak of the Model E.
```
const SHIP_EIME = {
	"ship_name":"SHIP_EIME",
	"node_definitions":{
		"IOE_MPU_BULKER":{
			"parent_node_path":"Beak/Claw Right",
			"position_data":{
				"position":[10, 3],
				"rotation":180
			},
			"properties":{
				"polygon":{
					"value":[27, -22, 21, -22, -23, -38, -29, -36, -33, -22, -29, -14, 19, 4, 19, 38, 5, 52, -19, 52, -33, -8, -37, -22, -41, -36, -43, -52, -23, -44],
					"method":"arr2vec2arr"
				},
				"MineralProcessingUnit/CollisionPolygon2D/polygon":{
					"value":[-35, 11, 19, 31, 25, 5, -29, -13],
					"method":"arr2vec2arr"
				},
			}
		},
		"IOE_MPU_FURNACE":{
			"parent_node_path":"Beak/Claw Right",
			"position_data":{
				"position":[0, -29],
				"rotation":180
			},
			"properties":{
				"polygon":{
					"value":[-53, -84, -25, -72, 3, -60, 17, -54, 9, -50, 3, -54, -27, -54, -35, -42, -17, 48, -8.99999, 56, 3.00001, 56, 9.00001, 48, 9, -14, 3, -18, 9, -24, 17, -18, 17, 56, 7.00001, 68, 7.00001, 78, -15, 62, -21, 58, -43, -42],
					"method":"arr2vec2arr"
				},
				"MineralProcessingUnit/CollisionPolygon2D/polygon":{
					"value":[-15, 56, 9.00001, 56, 9, -54, -39, -54],
					"method":"arr2vec2arr"
				},
			}
		},
	}
}
```