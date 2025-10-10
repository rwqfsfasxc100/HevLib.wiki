## Welcome to the HevLib wiki!

The wiki is to cover the more intricate functions of this library.

## EquipmentDriver
A collection of processes that the library performs, which makes the addition of equipment to the game considerably easier to do, alongside allowing for compatibility between mods that were historically mutually exclusive.

Most mods will make use of this functionality, considering the rest of the library is for a more niche programmatic use, so this section will be a bit more thoroughly fleshed out; however, if any part of the wiki is confusing, missing, or otherwise incorrect, please make an issue so I can rectify it asap.

[Setup and usage instructions can be found on it's dedicated page.](https://github.com/rwqfsfasxc100/HevLib/wiki/EquipmentDriver)

## MenuDriver
A collection of processes performed to add or modify to menus in the game. Due to the complexity of menu nodes, it currently only provides helpers that create buttons to provide specific data, such as save-specific information.

This currently is used only for save-specific buttons, however if there's any other helper functions you feel would make sense to provide, please open an issue for the request.

[Setup and usage instructions can be found on it's dedicated page.](https://github.com/rwqfsfasxc100/HevLib/wiki/MenuDriver)

## Pointers
These are files that group common functions together to be called at any point in a script. Files are located at `res://HevLib/pointers/`, and can be called by using `preload()` or `load()` 
> [!WARNING]
> `load()` is preferred for ModMain cases. Using `preload()` does allow for functions to be autocompleted, which is useful and preferred for most body scripts, especially considering all functions start with a double underscore (`__`), however a script will fail to even initialize if a resource loaded by `preload()` fails to initialize or does not exist, which makes it especially hard to ensure the library is correctly installed for mods (see mod checker scripts).

[A list of all pointers with brief descriptions can be found on its page here.](https://github.com/rwqfsfasxc100/HevLib/wiki/Pointers)

## Library Data Pointer & the Variable Node
### HevLib Library-Specific Pointer

A pointer exists in the folder to purely aide with the development of mods with it, being located at `res://HevLib/pointers/HevLib.gd`. It's purpose is to provide information about the library to reduce the need for mod developers to go back to documentation or look at the files themselves. Many of these use the `developer_hint` variant you may have seen if you delved into the pointers yourself.

This pointer can be accessed like any other pointer would, and provides the following functions:
* `__get_lib_variables()` - Likely the only function useful outside of information on the library, this fetches all data from the library's variable node at the time it was run.
* `__get_lib_pointers(return_as_full_path: bool = false)` - returns an array of the pointer filenames, with the optional boolean converting them to full res:// paths
* `__get_pointer_functions(pointer: String)` - returns the function list of a pointer. Pointer string can be any level of accessing the pointer (just filename, or partial / full paths to it), however it needs the exact filename and extension (e.g. `FileAccess.gd`)
* `__get_library_functionality` - returns a dictionary containing `__get_pointer_functions` being iterated on all pointers from `__get_lib_pointers`. Useful if you want everything at once

A Node is added to the root after the Autoloads have been properly initialized, which provides a few variables that are used by some functions and can be helpful to get.

All variables can be fetched with the function `__get_lib_variables()`, and will provide a dictionary containing all variables. If it's optimal that only specific variables are fetched, they can be done manually by fetching the variable node through the following methods:

If your node is in the main scene tree, you can obtain access to it with the following variable:
```
var HevLibVariables = get_node("/root/HevLib~Variables")
```

If the node is not in the main tree, a small modification is needed to be used. Any autoload function can be used, just the ModLoader node is used for example. 
```
var HevLibVariables = ModLoader.get_node("/root/HevLib~Variables")
```

The node provides the following variables:
#### AchievementData

* Returns a dictionary with four keys:
  * allAchievements is an array of names of all achievements currently in-game
  * unlockedAchievements is an array of names of all achievements currently unlocked in the achievements file
  * lockedAchievements is the inverse, listing the names of all locked achievements
  * stats are the names of all the current stats tracked, all with the stat: prefix
* Replaces the old functionality of the `__get_achievement_data()` function

#### AchievementPercentageStats

* Returns an array of arrays containing the Steam completion percentages of achievements
* Each array is formatted as follows: [ACHIEVEMENT_NAME: String, PERCENTAGE: float]
* Has to wait for the Steam server to return the data, is Null otherwise

