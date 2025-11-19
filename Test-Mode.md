# Test Mode
Some new genes, xenotype and other mechanics are in the so-called Test Mode before being fully added to the mod. Sometimes they can be there for a very long time, for one reason or another.

Below will be instructions for activating the test mode, keep in mind that this will **require the presence of all released DLC**.

It is strictly **not recommended to use the steam version in this mode**. Since the test mode is my playground in which I can change anything from update to update that **can break saves**.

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
		<li>1.5</li>
		<li>1.6</li>
		<li>1.7</li>
		<li>1.8</li>
		<li>1.9</li>
		<li>2.0</li>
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