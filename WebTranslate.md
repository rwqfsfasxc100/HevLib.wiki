# Description
WebTranslate(.gd) is a pointer that provides a set of functions that allow a mod's translations to be added or updated without the need for a direct update to the mod. These functions do rely upon Autoloads to be accessible, and in the case of __webtranslate_timed(), the library variable node to have loaded as well, so the commands cannot be run from a Mod Main's _init() function.

These functions *can* provide direct translations from the web, however I would recommend storing at least a couple of the core text translations within the mod. Updating pre-existing translations is extremely unreliable, and has not worked in most cases. A workaround is currently being figured out.

# Tools
### [__webtranslate](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate) [FUNCTION]
Scans a Github repository for a setup translation folder and updates translations from it, while storing to a cache folder to be automatically updated on future startups of the game.
### [__webtranslate_reset](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate_reset) [FUNCTION]
Clears the translation cache for a repository.
### [__webtranslate_timed](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate_timed) [FUNCTION]
Functionally identical to __webtranslate, however will repetitively run on a timer, which runs every 30 minutes by default