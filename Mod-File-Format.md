# Mod File Format
All Mods should be stored in a .zip file using the following structure:

```
├── zipName.zip
│   ├── RAW
|   |   ├── ASSETS
|   |   |   ├── Maps
|   |   |   |   ├── skyboxes
|   |   |   |   |   ├── riots_sru_skybox.dds
│   ├── WAD   
|   |   ├── Champions
│   |   ├── Maps
|   |   |   ├── Shipping
|   |   |   |   ├── Map11.wad.client
|   |   |   |   |   ├── ASSETS
|   |   |   |   |   |   ├── Maps
|   |   |   |   |   |   |   ├── skyboxes
|   |   |   |   |   |   |   |   ├── riots_sru_skybox.dds
│   ├── __meta__
|   |   |── info.json
|   |   ├── image.png
```

***

### RAW Folder
This is used to store raw files for the mod installer. There is no special wad placement here. The software detects which WAD files it needs to edit in order to install the files. 

**Do not place new files into this folder as the software won't be able to know in which WAD they belong**

***

### WAD Folder
The best way to store files in a mod archive is the same way as they are stored in the League folder.
You follow the exact folder structure after `Game\DATA\FINAL` and instead of placing a WAD file there, you create a folder with the same name as the WAD file you want to edit. In that folder you will place the files that should belong to that WAD file.

***

### `__meta__` Folder
This folder is used to store metadata about the mod.

### info.json
Used to store general information about the mod.

Format:
```
{
  "Name": "Snow Rift",
  "Author": "Crauzer",
  "Version": "1.0.0",
  "Description": "Snow skin for Summoners Rift"
}
```
Please note that, Fantome for example, serializes and deserializes the `Version` property into a `Version` class using a `VersionConverter`. This is due to the fact that serializing the class without it results in the JSON writer writing the property as a class and not a string.

### image.png **(optional)**
Image that can be displayed to identify the mod.