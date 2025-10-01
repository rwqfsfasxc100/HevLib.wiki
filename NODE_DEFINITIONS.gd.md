This file stores basic information about a node or tree of nodes loaded from a scene which you want added to ships. These act purely as references, and don't immediately warrant them to be added to ships. 

Data stored here is in a collection of constants formatted in dictionaries (e.g. `const example= {}`). The naming of the constants are also important, as these are the identifiers used to add them to ships from other processes.

* Required values: These are the bare minimum properties that have to be set to allow for the node to be added.
  * `path` (type: `String`) - The filepath to the scene you want to reference.
> [!WARNING]
> This method currently does not work for vanilla scenes in release builds due to this method loading scenes to memory before they're loaded. 
> If you want to add a vanilla scene, please create a new scene and have the root be the vanilla scene as an instance. Loading this scene causes the vanilla scene to load properly, countering the issue at hand.

* Optional values: These are properties that set default properties for the nodes, as well as any properties that define behaviour when being processed for a ship.
  * `position` (type: `Array`, default: `[0,0]`) - The default node position (if the node has a position property). Stored as an array with two integer/float values as it makes processing quicker than Vector2D.
  * `rotation` (type: `int/float`, default: `0.0`) - The default node rotation (if the node has a rotation property). Can be stored as either an integer or float as both modify equally.
  * `scale` (type: `Array`, default: `[1]/[1,1]`) - The default node scale (if the node has a scale property). Stored as an array as it's more efficient, and having only one integer/float in the array sets both x and y values equally.
  * `ships_to_ignore` (type: `PoolStringArray`, default: `[]`) - An array of ship names for ships to not apply the node to. This is useful for preventing nodes from the base ship or specific variants, but not the rest of a ship's variants.
  * `recurse_to_variants` (type: `bool`, default: `true`) - A boolean to decide whether the node should be added to variants if added only from the base ship name. This should be preferred over `ships_to_ignore` for ship specific modifications, as this means that ship variants added via other mods won't receive undesirable modifications.
  * `properties` (type: `Dictionary`, default: `{}`) - Specific property modification for the node or any child nodes. See a section below for formatting this.

#### Property Formatting

The basic formatting for a property dictionary goes as follows:
```
{
	"property":{
		"value":"example"
	},
	"path/to/node/property:{
		"value":[0,1,2,3],
		"method":"arr2vec2arr"
	}
}
```
Each entry in the dictionary is the property (and path to subnode). If any forward slashes (`/`) exist in the entry, anything before the last slash will be treated as a node path, and stuff after is treated as the property (i.e. for a file structure of Root/Node2D/CollisionPolygon2D, an entry of `Node2D/CollisionPolygon2D/polygon` will modify the polygon property of the collision node. an entry of `visible` will modify the root node's visibility)

Most entries will have a `value` property (excluding very specific methods). This will be the value passed as the modification (or parsed through a method if one is set)

If you want any special formatting or behaviour that will be performed on the value (or other data) before the value is set on the node, you'll want to set a `method` value. Some methods will not use a value, or require additional input variables, these will be stated for each method's case.

* `arr2vec2arr`
  * Used to convert an array containing only integers or floats into a PoolVector2Array. The array must have an even length, or will return an empty array.
* `arr2vec2`
  * Used to convert an array containing only integers or floats into a Vector2. Unlike arr2vec2arr, does not limit by array size, and takes only the first two entries in the array. If the array has a size of one, both x and y values will be the same value.
* `copy`
  * Used to copy a property from a node relative to the `ship-ctrl.gd` script (aka. the ship's root node) to the property. This does not use a `value` entry.
  * Input properties:
    * `node_path` - string for the node path relative to the ship root. If omitted or left blank (`""`), the node is set to the ship-ctrl.gd file.
    * `property` - specific property to copy from the node found at `node_path`. If omitted, uses the same property name as the one being modified.
* `center_to_ship`
  * Used to center the node relative to the ship. It negates any position changes made in the tree from the ship root to this node (and optionally any scaling changes). This can be used in tandem with a position property change (different from the position property from earlier, this time using a direct change) if you desire to have the specific node moved relative to the ship rather than node tree. This method does not use a `value` entry.
  * Input properties:
    * `ignore_scaling` - if set to true, it inverts any scaling changes made by the node tree. Is set to false by default.
* `invert_scaling`
  * A copy of the scale inversion from the `center_to_ship` method, just as a standalone method. Sets the value as a Vector2 that acts as an inverse scale.

#### Examples
These are numerous examples for using each functional part of this functionality set.
All examples come from the Industries of Enceladus mod.

This first example has a large number of modifications, so each will be broken down:
* path - the path scene to load
* position - the node's default position being set to Vector2(-32,-92)
* scale - the node's default scale being set to Vector2(1,1)
* rotation - setting the node's default rotation to 0 rad
* ships_to_ignore - array of strings containing the ship names of all ships to ignore for the addition of the node

Properties - breakdown of the properties dictionary:
* polygon - setting the scene's root node polygon shape:
  * method - using the arr2vec2arr method for the value
  * value - the array for conversion into a PoolVector2Array
* ProcessingArea/ZoneTop/polygon - setting the polygon of the subnode at Node/ProcessingArea/ZoneTop. Same setup as polygon for the base node and the ProcessingArea/ZoneBottom subnode
* 
```
const IOE_PREPROC_0x30 = {
	"path":"res://IndustriesOfEnceladusRewrite/ships/modules/CargoAuxPreProc0x30.tscn",
	"position":[-32,-92],
	"scale":[1],
	"rotation":0,
	"properties":{
		"polygon":{
			"value":[0, 14, 0, -14, 6, -6, 12, -4, 12, 4, 6, 6],
			"method":"arr2vec2arr"
		},
		"ProcessingArea/ZoneTop/polygon":{
			"value":[26, 0, 0, -8, -26, 0],
			"method":"arr2vec2arr"
		},
		"ProcessingArea/ZoneBottom/polygon":{
			"value":[26, 0, 0, 8, -26, 0],
			"method":"arr2vec2arr"
		}
	},
	"ships_to_ignore":[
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
	]
}
```
This second example uses a lot of similar things seen before, however the recurse_to_variants being set to false is the main change made by this example
```
const IOE_OCP_TURRET_BAY_LOWER = {
	"path":"res://IndustriesOfEnceladusRewrite/weapons/node_instances/WeaponSlot.tscn",
	"recurse_to_variants":false,
	"position":[210,180],
	"rotation":90,
	"properties":{
		"z_index":{
			"value":32
		},
		"slot":{
			"value":"turretRight"
		},
		"toggleCommand":{
			"value":"ship_slot_8"
		}
	}
}
```

This third example isn't set from any pre-existing example, but is a snippet of a properties node where other methods are used

* ProcessingArea/ZoneTop/position
  * modifies the `ProcessingArea/ZoneTop` subnode's `position` property
  * `center_to_ship` - method use to set the position of the node to the ship's center
  * `ignore_scaling` - Setting it to reverse scalings for the node.
* ProcessingArea/ZoneTop/polygon
  * modifies the `ProcessingArea/ZoneTop` subnode's `polygon` property
  * copy - using the copy method, copying data from a node already present on the ship
  * node_path - the path to the node, relative to the ship root (similar to using `get_node()`)
* ProcessingArea/ZoneTop/scale
  * Modifying the scale a second time to ensure the proper scale is used via the `invert_scaling` method
```
"properties":{
	"ProcessingArea/ZoneTop/position":{
		"method":"center_to_ship",
		"ignore_scaling":true
	},
	"ProcessingArea/ZoneTop/polygon":{
		"method":"copy",
		"node_path":"CargoHoldArea/CollisionPolygon2D"
	},
	"ProcessingArea/ZoneTop/scale":{
		"method":"invert_scaling",
	},
}
```