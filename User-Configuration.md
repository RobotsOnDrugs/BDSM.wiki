As of v0.3, the configuration file is simplified and BDSM will automatically migrate from the old configuration or create a new configuration file for you with a wizard if the file is missing. The new layout is documented here in case you need to change your configuration later.

The defaults are as follows:
```yaml
GamePath: D:\GameFolderHere
OptionalModpacks:
  Main: true # Sideloader Modpack
  MEShaders: true # Sideloader Modpack - MaterialEditor Shaders
  UncensorSelector: true # Sideloader Modpack - Uncensor Selector
  Exclusive: true # Sideloader Modpack - Exclusive HS2 or Sideloader Modpack - Exclusive AIS
  StudioMaps: false # Sideloader Modpack - Maps
  HS2Maps: true # Sideloader Modpack - Maps (HS2 Game)
  Studio: false # Sideloader Modpack - Studio
  BleedingEdge: false # Sideloader Modpack - Bleeding Edge
  Userdata: true # UserData
PromptToContinue: true
```

`GamePath` is where your game is located (where `HoneySelect2.exe` or `AI-Shoujo.exe` is). Do not use the mods folder here.

`OptionalModpacks` is where you pick which optional packs you want. Setting any of these to `false` will not delete existing files.
 - `Main`, `MEShaders`, `UncensorSelector`, and `Exclusive` should generally be left set to `true`. The wizard will not prompt for these and will set them to `true`, but you may set any of them to `false` in the configuration file if you need to. If `Exclusive` is set to true, only the exclusive modpack for your game will be downloaded.
 - `StudioMaps` enables download of extra maps for use in the studio. Recommended for studio usage, but is not useful for main game play. By default, this is set to `true` if you have `Studio` set to `true` and `false` otherwise.
 - `HS2Maps` enables download of extra maps that are usable for H-scenes in Honey Select 2 as well as the studio. This has no effect if your game is AIS and will not download HS2-specific maps even if set to `true`.
 - `Studio` enables download of mods that work exclusively in the studio. This pack is very large and recommended only if you will use the studio.
 - `BleedingEdge` enables download of experimental bleeding-edge mods. Do note that this pack can be somewhat large and these mods can cause issues, so this is not recommended for most people. Also note that there is currently no detection for mods that have been deemed stable and moved to one of the main packs, and such mods will be redownloaded.
 - `UserData` refers to character and clothing cards that are part of the sideloader modpack.

If `PromptToContinue` is set to true, it will stop and ask you to continue before downloading or deleting files. If set to `false`, it will proceed without any confirmation. Be absolutely certain that your GamePath is correct before setting this to `false` or you may end up deleting a lot of files or redownloading a lot of files you already have. Only set this to `false` if you need to have it run unattended and your configuration is 100% correct.

Run `BDSM.exe` once you have it configured.