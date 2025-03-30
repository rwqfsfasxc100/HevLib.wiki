# Description
WebTranslate is a group of functions that allow a mod's translations to be added or updated without the need for a direct update to the mod. These functions do rely upon Autoloads to be accessible, and in the case of __webtranslate_timed(), the library variable node to have loaded as well, so cannot be run from _init().

These functions *can* provide direct translations from the web, however I would recommend storing at least a couple of the main translations within the mod, as some will be loaded before the translations can be downloaded (title screen translations or those provided through Autoloads are a good example of them), and won't be applied until after a restart. This can be mitigated for cases where you can constantly update a translation through a _process(delta) or _physics_process(delta) loop, however this may not be accessible for all cases.

# Tools
[__webtranslate(URL)](https://github.com/rwqfsfasxc100/HevLib/wiki/__webtranslate) [FUNCTION]

__webtranslate_reset(URL) [FUNCTION]

__webtranslate_timed(URL, MINUTES_DELAY) [FUNCTION]