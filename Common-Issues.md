# Fantome not Starting
There have been numerous people reporting problems with Fantome not opening after they click the executable.

## Unsupported Windows Version
Fantome can only be run on Windows 10 on build 1607 and higher. **It is recommended that you update to the latest Windows 10 version if you can't launch Fantome**.

This is because Fantome uses .NET Framework 4.8 which is supported only on the newer builds of Windows.

[Download .NET Framework 4.8 Runtime](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-web-installer)

## Garena
For now Fantome does not support the Garena server. If you are interested in following the development for Fantome 1.0. You can do so [here](https://github.com/LoL-Fantome/Fantome/projects/2).

## Corrupted ZIP extraction
The issue with Fantome not starting can also sometimes be linked to the extracted files being corrupted somehow. This can be fixed by just extracting Fantome from the release archive again.

***

# Fantome crashing on Mod Installation/Uninstallation
This can happen if your **FILE_INDEX.json** and **MOD_DATABASE.json** files get somehow corrupted. This should not happen, if it does then please report it to me. You can fix this by deleting both of those files from the Fantome directory along with the Overlay folder.

***

# Installed Mods not working in-game
This can happen either when the mod is not correctly made (Fantome should be able to detect this and report it to the user) or when Fantome is located in a path with Non-ASCII characters. This happens when you have Russian, Chinese, Japanese or w/e characters in your path where Fantome is located.

Bad Path: C:\Users\Плохо\Fantome

Good Path: C:\Users\ActualUserNameInEnglish\Fantome

It doesn't matter where Fantome is located. Just make sure the path to it does not contain Unicode characters mentioned above.