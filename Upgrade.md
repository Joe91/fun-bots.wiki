Download the desired version and replace the old one (or update it with VUMM).

You might need to rename the folder or just replace the content.

What to keep:
* `mod.db` holds the paths of the maps, the permissions and the settings you saved in the in-game settings. A new version ships its own `mod.db` with the newest paths and navigation meshes, so only keep your old one if you recorded your own paths.
* To keep your **settings and permissions**, export them before the upgrade and import them afterwards: *Settings → Export / Import* in the fun-bots-helper (`fun-bots-helper.cmd` / `fun-bots-helper.sh`), stored in `permission_and_config/`.
* To keep **paths you recorded**, export them before the upgrade (*Traces → Export*, into `mapfiles/`) and import them into the new version (*Traces → Import*).

Settings names change between major versions now and then (3.6.0: the old "Aim Worsening" values are not taken over, use the new "Bot Aim Error" settings). Check the [changelog](https://github.com/Joe91/fun-bots/blob/master/.github/CHANGELOG.md).
