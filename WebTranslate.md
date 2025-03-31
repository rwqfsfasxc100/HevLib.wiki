# Description
WebTranslate is a group of functions that allow a mod's translations to be added or updated without the need for a direct update to the mod. These functions do rely upon Autoloads to be accessible, and in the case of __webtranslate_timed(), the library variable node to have loaded as well, so cannot be run from _init().

These functions *can* provide direct translations from the web, however I would recommend storing at least a couple of the main translations within the mod, as some will be loaded before the translations can be downloaded (title screen translations or those provided through Autoloads are a good example of them), and won't be applied until after a restart. This can be mitigated for cases where you can constantly update a translation through a _process(delta) or _physics_process(delta) loop, however this may not be accessible for all cases.

# Tools
### [__webtranslate](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate) [FUNCTION]
Scans a Github repository for a setup translation folder and updates translations from it, while storing to a cache folder to be automatically updated on future startups of the game.
### [__webtranslate_reset](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate_reset) [FUNCTION]
Clears the translation cache for a repository.
### [__webtranslate_timed](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate_timed) [FUNCTION]
Functionally identical to __webtranslate, however will repetitively run on a timer, which runs every 30 minutes by default