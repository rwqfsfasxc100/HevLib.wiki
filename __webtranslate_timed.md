## Syntax
`HevLib`.`__webtranslate_timed(URL: String, MINUTES_DELAY: int = 30, fallback: Array = [])`

> [!WARNING]
> This function cannot be ran on initialization of the game using `_init()` as it relies upon Autoloads to have been loaded and present to functions

An example script using the function is as follows
```
extends Node

# Repository URL used. Can have more data, however is considerably faster when it's the root to the repository such as the following example.
var URL = "https://github.com/rwqfsfasxc100/HevLib"

# Time between calls of the __webtranslate function. This isn't required, and if it is not provided and only URL is used, will be on a 30 minute timer
var MINUTES_DELAY = 35

# Fallback translations to use instead if the files cannot be fetched
var fallback = ["res://Mod_Name/i18n/en.txt", "res://Mod_Name/texts/jp.txt"]

# Calls the library to be able to utilize it's functions
var HevLib = preload("res://HevLib/Functions.gd").new()

func exampleFunction():
    # Calls the WebTranslate function with the desired repository URL
    HevLib.__webtranslate_timed(URL, MINUTES_DELAY, fallback)
```
See [__webtranslate](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate) for the setup of required files in the repository.