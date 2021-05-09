If you want to translate the mod in some other languages, you must create two language files.

### :ledger: UI
> **DEPRECATION:** With `Version 2.0.0`, language files not exist anymore in JavaScript. All these will now managed by LUA.

For the UI, you must create the language file in the directory `webui/languages/[xx_XX].js`. Please rename `[xx_XX]` to the new language code.

Please use these template: [webui/languages/DEFAULT.js](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/webui/languages/DEFAULT.js)

### :closed_book: LUA
For the Core, you must create the language file in the directory `ext/Shared/Languages/[xx_XX].lua`. Please rename `[xx_XX]` to the new language code.

Please use these template: [ext/Shared/Languages/DEFAULT.lua](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/ext/Shared/Languages/DEFAULT.lua)

### :rainbow_flag: Language build status

[![Build status](https://ci.appveyor.com/api/projects/status/m32v0gb03s3lkgrk?svg=true)](https://ci.appveyor.com/project/Bizarrus/bizzi)

Here you can see the status of the build process of our language files. With each commit, the language files are rebuildet.