## Syntax
`HevLib`.`__webtranslate_reset(URL)
This resets the translation cache of a given URL. An example script using this function works as follows:
```
extends Node

# Repository URL used. Can have more data, however is considerably faster when it's the root to the repository such as the following example.
var URL = "https://github.com/rwqfsfasxc100/HevLib"

# Calls the library to be able to utilize it's functions
var HevLib = preload("res://HevLib/Functions.gd").new()

func exampleFunction():
    # Calls the WebTranslate reset function with the desired repository URL. This will wipe the cache for it.
    HevLib.__webtranslate_reset(URL)
```
See [__webtranslate](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate)