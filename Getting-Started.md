_This guide is a preview and applies only to version 0.3, which has not yet been released._

Download the latest release from the [Releases](https://github.com/RobotsOnDrugs/BDSM/releases) page. In most cases, you will want the "self-contained" version, but if you have the latest .NET 7 runtime installed, you can use the smaller "fxdependent" release. You can extract the archive wherever you like. Open `UserConfiguration.default.yaml` with your favorite text editor, configure it to your liking, and save the file as UserConfiguration.yaml.

The defaults are as follows:
```yaml
GamePath: D:\GameFolderHere
OptionalModpacks:
 Studio: false
 BleedingEdge: false
 UserData: true
PromptToContinue: true
```
* `GamePath` is where your game is located (where `HoneySelect2.exe` or `AI-Shoujo.exe` is). Do not use the mods folder here.

* `OptionalModpacks` is where you pick which optional packs you want. If you want to download studio or bleeding edge mods, set the option to `true`. 

* `UserData` refers to character and clothing cards that are part of the sideloader modpack. Setting any of these to `false` will not delete existing files.
* If `PromptToContinue` is set to true, it will stop and ask you to continue before downloading or deleting files. If set to `false`, it will proceed without any confirmation. Be absolutely certain that your GamePath is correct before setting this to `false` or you may end up deleting a lot of files or redownloading a lot of files you already have. Only set this to `false` if you need to have it run unattended and your configuration is 100% correct.

Run `BDSM.exe` once you have it configured.