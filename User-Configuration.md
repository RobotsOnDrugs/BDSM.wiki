As of v0.3, the configuration file is simplified and BDSM will automatically migrate from the old configuration or create a new configuration file for you with a wizard if the file is missing. The new layout is documented here in case you need to change configuration later.

The defaults are as follows:
```yaml
GamePath: D:\GameFolderHere
OptionalModpacks:
 Studio: false
 BleedingEdge: false
 UserData: true
PromptToContinue: true
```
`GamePath` is where your game is located (where `HoneySelect2.exe` or `AI-Shoujo.exe` is). Do not use the mods folder here.

`OptionalModpacks` is where you pick which optional packs you want. Setting any of these to `false` will not delete existing files.
 - `Studio` enables download of mods that work exclusively in the studio. This pack is very large and recommended only if you will use the studio.
 - `BleedingEdge` enables download of experimental bleeding-edge mods. Do note that this pack is large and these can cause issues, so this is not recommended for most people. Also note that there is currently no detection for mods that have been deemed stable and moved to the main modpack, and these mods will be redownloaded when they appear in the main pack.
 - `UserData` refers to character and clothing cards that are part of the sideloader modpack.

If `PromptToContinue` is set to true, it will stop and ask you to continue before downloading or deleting files. If set to `false`, it will proceed without any confirmation. Be absolutely certain that your GamePath is correct before setting this to `false` or you may end up deleting a lot of files or redownloading a lot of files you already have. Only set this to `false` if you need to have it run unattended and your configuration is 100% correct.

Run `BDSM.exe` once you have it configured.