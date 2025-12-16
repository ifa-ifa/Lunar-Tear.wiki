This wiki is a guide on how to make mods using Lunar Tear. I may forget to update it sometimes so if you need help either create an issue or ask me on discord (@iiiba)

## Index  

Textures - [[Loose Textures]], [[Custom Archives]]  
Scripting - [[Scripts]], [[Game Lua API]], [[LT Lua API]]  
Plugins - [[Plugins]]  
Tables - [[Tables]] 

## Example mods

#### Loose textures

Any texture mod on nexus, including ones that were designed for special k injection, will work. For a direct example, see [Cruel Weapons over Virtuous Weapons by iffyuistatement](https://www.nexusmods.com/nierreplicant/mods/88)

#### Custom archives

This is virtually untested and has not been used for any mod except this proof of concpet: [See the proof of concept in Miscellaneous files](https://www.nexusmods.com/nierreplicant/mods/87?tab=files)

#### Scripts

[Automata UI](https://www.nexusmods.com/nierreplicant/mods/96), [Always Spawn Companions](https://www.nexusmods.com/nierreplicant/mods/93), [Shariyar music fix](https://www.nexusmods.com/nierreplicant/mods/92)

#### Tables

[Arachnophobia Mode](https://www.nexusmods.com/nierreplicant/mods/95)

### Plugins

[LTConsole (WIP)](https://github.com/ifa-ifa/LTConsole)

## Preparing a mod


Create your mod as a folder. To see where the differnet types of file should go, see the corresponding pages on this wiki. By default the mod name is the folder name. Mod names, wherever determined by folder name or manifest, must be unique. Duplicates will not be loaded. If multiple mods try loose load the same texture or table, the file from the alphebetically last mod will be loaded.

## Licensing

Lunar Tear Loader is licensed under GPL-2.0. If you distribute a plugin that uses the Lunar Tear Plugin API, the plugin must be open source and licensed under GPL-2.0 or compatible license. Other mods, even ones that use Lua bindings exposed by Lunar Tear, do not have this requirement.

## Config

If you create a config.ini file in your mods root directory you can access it using the C and Lua apis.

## Manifest

OPTIONAL - create a `manifest.json` to decouple the folder name form the mod name, which can make mod load lookups and complex interactions more consistent:

`LunarTear/mods/[mod]/manifest.json`:
```
{
	"Name" : "MyMod"
}
```

This is entirely optional and likely unnecessary for most cases. But it is useful as it makes api functions like `_LTIsModLoaded()` behave consisently. Even more optionally, define more fields like:

```
{
	"name" : "MyMod",
	"author": "ifaifa",
	"version": "1.0.0"
	"description:" "Mod desc here",
	"image" : "image.png"
}
```

You can use whatever characters you like for these fields. They are not read by the loader, they are for users convenience.













If you need any help, there are example mods posted on the nexus page. Or message me or tag me in the Nier modding discord

