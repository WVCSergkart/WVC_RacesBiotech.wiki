# Main
Welcome to the XenoGenes wiki!

The mod has a page on Steam, the Steam version is updated much less frequently. Either with major updates or with bug fixes.

Keep this in mind. Since the _wiki is updated relative to the repository_.

[Steam page](https://steamcommunity.com/sharedfiles/filedetails/?id=2886992038)

![biotechExtensionLogo_Git](https://github.com/user-attachments/assets/6b3d0aa2-35f4-468d-8583-7efa2777f25d)

## Focus
The main focus of the mod is on xenotypes, and only then on genes. First of all, when creating mechanics for genes, I create them for xenotypes that I plan to add.

So if you are interested in genes within a certain style, for example, mechanoid-like, then I recommend looking at xenotypes first. Their gene sets should contain most of the genes of this style.

## Updates
Despite the fact that the mod has already passed version 1.0.0, it still continues to be updated and supplemented with new content.

I try to make major updates compatible with old saves and always create snapshots before making destructive changes.

Therefore, for protracted playthroughs lasting half a year or a year, it is **strictly recommended** to use the **GitHub version** of the mod, and not the Steam one.

## DLC compatibility and support
The mod has full support for all released DLCs up to the Anomaly.

All genes were created and designed taking into account the DLC and should not have any logical or technical conflicts with them.

The mod also has a built-in auto-patcher for the Anomaly. Genes that should not work with mutants are automatically blacklisted.

## Performance impact
All genes have been created with a priority on minimal impact on performance, modification of vanilla code using harmony is kept to a minimum, and most functions using harmony can be disabled in the mod settings.

Thanks to this, genes do not affect tps if pawns do not have them. And even if the pawns have them, they are as performance friendly as possible.

# Work In Progress (Wiki)
At the moment, the wiki is still in progress and does not contain complete information about the mod.

At the moment, it is planned to add:
- Information about all genes that have unique mechanics.
- Complete information about all xenotypes with links to the involved mechanics of genes.
- Information about all serums contained in the mod, how to use them, where to find them, etc.
- Information about the buildings contained in the mod and their role.
- Information for modders, components and mechanics of the mod that can be safely (will not change destructively from update to update) used for other mods.

# Test Mode
Some new features, genes, mechanics, xenotypes (etc.) of the mod are hidden in test mode and will not be available during normal use of the mod.

All this can be in test mode for a very long time, for one reason or another.

Defs, mechanics, saved info and much more can change for everything that is in test mode. This can corrupt saves or create critical bugs, including crashes.

**Do not use test mode for the steam version of the mod!**

_If you understand the risks_ of using test features but still want to use them, here's what you need to do.

### For advanced users
Create a mod and in the About file set `<packageId>wvc.sergkart.test.tools</packageId>`

### For those who don't know how to create a mod folder
1) Create a folder with any name in the _Mods_ folder in the root folder of _Rimworld_.

![rimworld_xag_test_mode_1](https://github.com/user-attachments/assets/74cd932f-3a31-41a7-bece-08d47dc1c122)

The name is not important, in my example the folder is called **WVC_RacesBiotech_MoreXenotypes**

2) Then create a folder _About_ in it, and inside create a file _About_ with the _xml_ extension (You can just copy it from any mod and modify it).

![rimworld_xag_test_mode_3](https://github.com/user-attachments/assets/03cc8ba4-b96e-416b-88ff-662377714f5c)

![rimworld_xag_test_mode_4](https://github.com/user-attachments/assets/70ddae92-a82c-421a-80ec-5f871a9364e1)

3) Open the file About.xml with any text editor you like and replace all the contents with:

```
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>

<ModMetaData>
	<name>WVC - TEST Tool</name>
	<supportedVersions>
		<li>1.4</li>
		<li>1.5</li>
	</supportedVersions>
	<packageId>wvc.sergkart.test.tools</packageId>
	<description>Unlock test mode in WVC - Xenotypes and Genes.</description>
</ModMetaData>
```

And then save.

4) In any mod manager, add a mod named **WVC - TEST Tool** to the list of enabled mods.

![rimworld_xag_test_mode_2](https://github.com/user-attachments/assets/6e85558f-4ea3-44f1-94e5-5fb69cabd22c)

**Please note that everything that is in test mode is there for a reason. And I do not give any guarantee that it will not break anything.**

## Bug Report
Report any bugs found in the [issues](https://github.com/WVCSergkart/WVC_RacesBiotech/issues) thread, with a note indicating that you are using test mode.

_Please note_ that not everything that is in test mode will make it to release.