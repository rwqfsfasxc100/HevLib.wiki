## Syntax
`HevLib`.`__webtranslate(URL: String, fallback: Array = [], file_check: String = "")`

> [!WARNING]
> This function cannot be run on the initialisation of the game using `_init()` as it relies upon Autoloads to have been loaded and present to functions

An example script using the function is as follows
```
extends Node

# Repository URL used. Can have more data, however is considerably faster when it's the root to the repository such as the following example.
var URL = "https://github.com/rwqfsfasxc100/HevLib"

# Fallback translations to use instead if the files cannot be fetched. 
# Each entry in the array can be either a string or an array. Strings will define the translation file path, and default the CSV delimiter to `|`, while an array will have the URL string in index 0 and the delimiter string in index 1
var fallback = ["res://Mod_Name/i18n/en.txt", ["res://Mod_Name/texts/jp.txt","|"]]

# File check is a string of a filepath that WebTranslate will check to see if the file exists. If the file doesn't exist, the 

# Calls the library to be able to utilize it's functions
var HevLib = preload("res://HevLib/Functions.gd").new()

func exampleFunction():
    # Calls the WebTranslate function with the desired repository URL
    HevLib.__webtranslate(URL, fallback)
```
See [__webtranslate_reset](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate_reset) and [__weblate_timed](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate_timed)

> [!NOTE]
> It's ill-advised to rely upon this to provide all translations, rather to provide additional translations after release. Overriding pre-existing translations has had finicky and unreliable results. If you want to have translations updated from this only, I would recommend updating the translations using TranslationServer.translate() under a _process(delta) or _physics_process(delta) loop.

## Setting up the repository
This function scans the repository's filesystem for an index, in the form of `index.wt`. There can currently be only one index file, as support for multiple is not yet handled. Do not expect one specific file to work if you include multiple.

The index.wt will act as the locator for the root folder, and will load from other files in the same folder as it. An example file can be found in the `webtranslate_test` folder of this repository, and the syntax is as follows:
```
delim:<delimiter>
[selected file A]
[selected file B]
...
[selected file n]
```
The only required line is the `delim:` identifier, as whatever follows the colon will be used as the delimiter for the translation file. Anyone familiar with Za'krin's `updateTL()` function will be familiar with it works, as very frequently the `|` character is used for it. There can be no indent after the colon, as it will translate it literally.

The following lines will be the filenames of any files specifically chosen to translate from, in the event that non-translation files are located in the same folder. If none are provided, it will translate from all files in the folder

Each other file (such as the `en.txt` file in the `webtranslate_test` folder) will follow a similar pattern to Za'krin formatted translations due to their prevalence, so should be common to come across.