# Description
Equipment(.gd) is a pointer that provides functions that convert a dictionary of variables into data that can be read by this library to add equipment and slots to Enceladus's menus. Use of these requires new variables to be added to the ModMain.gd file, however they can be added to or removed from at any point, as anything in the variables at the time Enceladus's scene is loaded will be added as-is.

# Tools
[__make_equipment](https://github.com/rwqfsfasxc100/HevLib/wiki/__make_equipment) [FUNCTION]
Converts a dictionary containing common equipment data to a dictionary that can be read by the library to add equipment to slots

[__make_slot](https://github.com/rwqfsfasxc100/HevLib/wiki/__make_slot) [FUNCTION]
Converts a dictionary containing common slot data to a dictionary that can be read by the library to add equipment slots

# [Equipment Slot Grouping](https://github.com/rwqfsfasxc100/HevLib/wiki/Equipment-Slot-Grouping)
Equipment can be assigned to various groups that allows equipment and slots to systematically have equipment be assigned to it without the need for direct interactions. This can be handy for mods to have equipment added to another mod's slot without the need for directly supporting it.