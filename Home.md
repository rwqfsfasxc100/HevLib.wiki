## Welcome to the HevLib wiki!

The wiki is to cover the more intricate functions of this library.

## Pointers
These are files that group common functions together to be called at any point in a script. Files are located at `res://HevLib/pointers/`, and can be called by using `preload()` or `load()` (`preload()` is preferred as 99% of functions can be autocompleted, especially considering all functions start with a double underscore (`__`), however there are some exceptions that have to be manually written).

A list of all pointers with brief descriptions are as follows:

### Achievements.gd
This pointer contains functions that help with fetching information about the achievements or stats stored in the achievements.dv file, or getting stats externally from Steam servers.

**To Instance**: `var Achievements = preload("res://HevLib/pointers/Achievements.gd")`

### ConfigDriver.gd
This pointer contains functions useful for getting data from or manipulating data stored in INI-formatted config files.

**To Instance**: `var ConfigDriver = preload("res://HevLib/pointers/ConfigDriver.gd")`

### DataFormat.gd
This pointer contains functions useful for formatting or comparing information, usually used for display purposes.

**To Instance**: `var DataFormat = preload("res://HevLib/pointers/DataFormat.gd")`

### Equipment.gd
This pointer contains functions used internally for EquipmentDriver functionality. These functions shouldn't have much use for other developers, however are available if a use-case is needed.

**To Instance**: `var Equipment = preload("res://HevLib/pointers/Equipment.gd")`

### Events.gd
This pointer provides functions that allows events to be spawned on-demand when in the ring.

**To Instance**: `var Events = preload("res://HevLib/pointers/Events.gd")

### FileAccess.gd
This pointer provides functions to make the fetching of file data easier.

**To Instance**: `var FileAccess = preload("res://HevLib/pointers/FileAccess.gd")`

### FolderAccess.gd
This pointer provides functions to get information from or manipulate files within folders.

**To Instance**: `var FolderAccess = preload("res://HevLib/pointers/FolderAccess.gd")`

### Github.gd
This pointer provides functions to help with fetching data from a GitHub repository.

**To Instance**: `var Github = preload("res://HevLib/pointers/Github.gd")`

### HevLib.gd
This pointer provides functions that fetch information about the library itself.

**To Instance**: `var HevLib = preload("res://HevLib/pointers/HevLib.gd")`

### ManifestV1.gd
This pointer provides functions to get data from MV1-era ModMenu data fetching

**To Instance**: `var ManifestV1 = preload("res://HevLib/pointers/ManifestV1.gd")`

### ManifestV2.gd
This pointer provides functions with more up-to-date mod data fetching tools, including semantic versioning and formatting support of manifest versions 1 through 2.x.

**To Instance**: `var ManifestV2 = preload("res://HevLib/pointers/ManifestV2.gd")`

### NodeAccess.gd
This pointer provides functions to fetch information from or modify nodes in a tree.

**To Instance**: `var NodeAccess = preload("res://HevLib/pointers/NodeAccess.gd")`

### TimeAccess.gd
This pointer provides functions to compare against or modify time dictionaries.

**To Instance**: `var TimeAccess = preload("res://HevLib/pointers/TimeAccess.gd")`

### Translations.gd
This pointer provides functions to aide with adding translation strings.

**To Instance**: `var Translations = preload("res://HevLib/pointers/Translations.gd")`

### WebTranslate.gd
This pointer provides functions to fetch translations from the web in a GitHub repository.

**To Instance**: `var WebTranslate = preload("res://HevLib/pointers/WebTranslate.gd")`

### Zip.gd
This pointer provides functions to get info or files from a zip file.

**To Instance**: `var Zip = preload("res://HevLib/pointers/Zip.gd")`