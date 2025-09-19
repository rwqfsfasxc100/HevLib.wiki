This file stores information about auxiliary power units to be added to the slot. It is almost equivalent to modifying the `AuxSlot.tscn` file, with a few adjustments to fit a text-based environment.

Data for the aux units is stored in constants to make data retrieval efficient and quick (e.g. `const EXAMPLE_MPDG = {}`, `const EXAMPLE_SMES = {}`). The names of the constants do not matter. Do note that if any constant isn't formatted properly, it may cause severe issues.

* Required Values: These are the bare minimum for the slot, as well as setting what type of unit it's going to be.
  * `type` (type: `String`) - this is what defines the type of unit being installed. Can be either `MPDG` or `SMES`. It is not case sensitive.
  * `system` (type: `String`) - this is the name and identifier string of the equipment. It helps keep the equipment unique.

* Optional Values (MPDG): These are the settable values used when the type is set to `MPDG`
  * `price` (type: `int`, default: `30000`) - Equivalent to the `repairReplacementPrice` property, defines the resell value of the unit.
  * `repair_time` (type: `int`, default: `1`) - Equivalent to `repairReplacementTime`, repair time if and when AUX units get a damage model. Currently useless
  * `fix_price` (type: `int`, default: `5000`) - Equivalent to `repairFixPrice`, fix price if and when AUX units get a damage model. Currently useless
  * `fix_time` (type: `int`, default: `4`) - Equivalent to `repairFixTime`, fix time if and when AUX units get a damage model. Currently useless
  * `command` (type: `String`, default: `""`) - Equivalent to `command`, leftover code from thrusters. Technical value that accepts control actions. Shouldn't be used
  * `power_draw` (type: `float`, default: `50000.0`) - Equivalent to `powerDraw`, the power consumption of the unit measured in kW.
  * `thermal` (type: `float`, default: `500000.0`) - Equivalent to `thermal`, the thermal power draw of the unit measured in kW
  * `power_supply` (type: `float`, default: `350000.0`) - Equivalent to `powerSupply`, the power produced from the unit, measured in kW
  * `windup_time` (type: `int`, default: `2`) - Equivalent to `windupTime`, the time it takes for the MPDG to reach maximum power output, measured in seconds
  * `mass` (type: `float`, default: `0.0`) - Equivalent to `mass`, the mass of the unit measured in KG

* Optional Values (SMES): These are the settable values used when the type is set to `MPDG`
  * `price` (type: `int`, default: `40000`) - Equivalent to the `repairReplacementPrice` property, defines the resell value of the unit.
  * `repair_time` (type: `int`, default: `1`) - Equivalent to `repairReplacementTime`, repair time if and when AUX units get a damage model. Currently useless
  * `fix_price` (type: `int`, default: `25000`) - Equivalent to `repairFixPrice`, fix price if and when AUX units get a damage model. Currently useless
  * `fix_time` (type: `int`, default: `4`) - Equivalent to `repairFixTime`, fix time if and when AUX units get a damage model. Currently useless
  * `capacitor_ratio` (type: `float`, default: `0.9`) - Equivalent to `capacitorRatio`, used to determine the dropoff percentage
  * `command` (type: `String`, default: `""`) - Equivalent to `command`, leftover code from thrusters. Technical value that accepts control actions. Shouldn't be used
  * `power_draw` (type: `float`, default: `50000.0`) - Equivalent to `powerDraw`, the power consumption of the unit measured in kW.
  * `capacity` (type: `float`, default: `600000.0`) - Equivalent to `capacity`, the storage capacity of the unit measured in kJ
  * `power_supply` (type: `float`, default: `200000.0`) - Equivalent to `powerSupply`, the power produced from the unit, measured in kW
  * `switch_time` (type: `int`, default: `2`) - Equivalent to `windupTime`, the time it takes for the unit to switch on or off
  * `mass` (type: `float`, default: `0.0`) - Equivalent to `mass`, the mass of the unit measured in KG


#### Examples
These two examples come from the Industries of Enceladus mod.

**MPDG Example**
```
const MPI = {
	"type":"MPDG",
	"system":"SYSTEM_AUX_MPD_2000",
	"price":1425000,
	"power_draw":300000,
	"thermal":500000,
	"power_supply":2000000,
	"windup_time":15,
	"mass":16660
}
```

**SMES Example**
```
const OPS = {
	"type":"SMES",
	"system":"SYSTEM_AUX_SMES_10K",
	"price":140000,
	"power_draw":50000,
	"power_supply":10000000,
	"capacity":10000000,
	"mass":6500
}
```